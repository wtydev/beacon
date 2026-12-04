# Beacon: Product Requirements

Working name. Self-hosted telemetry for our own Apple apps: in-app analytics,
verified subscription revenue, users and downloads, and crashes, joined
through one anonymous install ID and shown on one dashboard.

- **Status:** requirements agreed, nothing built yet.
- **Scope:** personal use on our own VPS. No monetization, hosted version or
  public launch is planned.
- **Apps:** Remeli first, then pricelet, trakk, otterdays.

---

## 1. Problem

Our app data is spread across tools that can't be joined:

- **App Store Connect** has downloads, store conversion and aggregate
  subscription numbers, a day or more late.
- **Xcode Organizer** has sampled crashes from users who opted in.
- **Third-party analytics** (TelemetryDeck, Umami, Firebase) has events but no
  verified revenue and no crash link. RevenueCat-style tools take a revenue cut.

None of them can answer questions that need per-install joins:

- "Of the people who hit the paywall limit, what % paid within 7 days?"
- "Did this crash hit paying users? Did they churn afterwards?"
- "How does trial conversion differ by app version?"

## 2. Users

- **Owner (us):** a solo or very small team of iOS developers running a
  handful of apps. Reads the dashboard daily, debugs crashes, watches revenue.
- **Optional invited members:** read or edit access to the same dashboard.

## 3. Goals and success criteria

| # | Goal | Done when |
|---|---|---|
| G1 | **Analytics:** events, screens, sessions, funnels, retention, paths | Remeli's event list shows up within a minute; a funnel and a D1/D7/D30 retention grid render from real data |
| G2 | **Revenue:** RevenueCat-equivalent metrics, verified with Apple | MRR, active subscriptions, trials, conversion, churn, refunds match App Store Connect within normal estimate error for a full month |
| G3 | **Users and downloads:** installs, DAU/WAU/MAU, versions, countries, plus App Store downloads | Downloads from App Store Connect and installs from the SDK appear side by side |
| G4 | **Crashes:** symbolicated crashes and hangs, grouped into issues, with alerts | A test crash shows function, file and line, and an email alert fires for a new issue |
| G5 | **One joined view** per install: events, purchases and crashes on one timeline | The questions in §1 can be answered from the dashboard without SQL |
| G6 | **Cheap and simple to run** | `docker compose up` on a $5–10 VPS, nightly off-server backups, restore tested |

## 4. Non-goals

- Android/Google Play, React Native/Expo, web analytics. The protocol and data
  model stay platform-neutral (`projects.platform`) so they can be added
  later. Web analytics, if needed, comes from a stock Umami container on the
  same VPS.
- Monetization, billing, public sign-up, multi-tenant hosting.
- Rebuilding what App Store Connect already does well (store impressions,
  conversion, benchmarks). Beacon pulls that data in instead.
- Session replay, heatmaps, ad attribution, A/B testing, remote config,
  paywall builder, uptime monitoring.

---

## 5. Privacy requirements

Hard rules, not settings. Apps using Beacon must qualify for Apple's lightest
category: no App Tracking Transparency prompt, `NSPrivacyTracking = false`,
and all data **Not Linked to You** and **Not Used to Track You**.

- **P1. No personal data.** No names, emails, phone numbers, IDFA, IDFV,
  contacts or free-text user content in built-in events. Ingest rejects
  property values that look like emails or phone numbers and counts them on
  the dashboard.
- **P2. Install ID only.** A random UUID created on first launch, stored in
  `UserDefaults`, reset on reinstall. Never derived from device signals. No
  fingerprinting of any kind.
- **P3. IP addresses are never stored.** At ingest, the IP may be used in
  memory to look up **coarse location** (country and region only, never city
  or finer) and as a salted hash with a daily rotating salt for rate
  limiting. It is then discarded. Caddy access logs are off.
- **P4. Location fallback.** If the IP lookup fails, country comes from
  `Locale.current.region`. Both are stored as separate fields
  (`geo_country`, `locale_region`).
- **P5. Purchases link to the install ID** through StoreKit's
  `appAccountToken`, never to an account or person.
- **P6. No cross-project joins.** Data from different apps is never combined
  at the install level.
- **P7. Opt-out and deletion.** `Beacon.isEnabled = false` stops sending and
  clears the queue. A deletion endpoint removes everything for an install ID.
- **P8. Retention.** Raw events 13 months, crash events 90 days, rollups kept
  indefinitely. Configurable per project.
- **P9. Deliverables.** The SDK ships `PrivacyInfo.xcprivacy`. A privacy label
  guide lists what to declare: Product Interaction, Crash Data, Performance
  Data, Purchase History and Coarse Location, all Not Linked to You. It warns
  that using an app's own account ID would make data Linked to You.

---

## 6. Functional requirements

### 6.1 Swift SDK

```swift
Beacon.start(.init(endpoint: url, ingestKey: "pk_live_…", environment: .automatic))
Beacon.track("person_added", ["source": "contacts", "count": 3])
Beacon.screen("PersonProfile")                 // or .beaconScreen("…") modifier
Beacon.capture(error, context: ["phase": "photo_import"])
Beacon.report(message: "Sync stalled", level: .warning)
product.purchase(options: [Beacon.appAccountToken])
Beacon.purchased(transaction)
Beacon.isEnabled = false
Beacon.installID
```

- **S1.** Swift 6, Swift Package Manager, zero dependencies, iOS 17+ / macOS 14+.
- **S2.** Environment detection: debug, simulator and TestFlight go to
  `sandbox`; App Store builds go to `production`. Sandbox data is kept separate
  and toggled in the UI.
- **S3.** Automatic, each can be turned off:
  - `app_installed` and `app_updated`
  - sessions: start on foreground, end after 30 s in background
  - MetricKit subscriber: crash, hang, CPU and disk-write diagnostics, plus
    daily metrics (launch time, hang rate, memory, battery)
  - StoreKit `Transaction.updates` observer, plus a one-time `Transaction.all`
    report for backfill
  - breadcrumbs: last 50 SDK events, attached to errors and crashes
- **S4.** Context attached to every event: app version and build, OS version,
  device class, locale region, language, dark/light mode, text size and bold
  text settings, run context (debug/TestFlight/App Store).
- **S5.** Event properties are String, Int, Double or Bool. Names match
  `^[a-z][a-z0-9_]{0,63}$`; at most 25 properties; keys ≤ 64 chars; string
  values ≤ 256 chars.
- **S6.** Transport: on-disk JSON Lines queue (excluded from backup, capped at
  5 MB, oldest dropped first). Sends every 30 s, at 50 events or on background.
  Gzipped `POST /v1/batch`, exponential backoff with jitter, batch UUID and
  sequence numbers for server-side dedup.
- **S7.** Never throws into the app or blocks the main thread. Logs through
  `OSLog` only.

### 6.2 Analytics

- **A1.** Event explorer: counts over time, filter and group by any property,
  live event stream, event definitions list with first and last seen.
- **A2.** Sessions: count, duration, sessions per user.
- **A3.** Funnels: ordered steps with a conversion window, broken down by
  version or country, saved per project.
- **A4.** Retention: D1/D7/D30 and weekly cohort grids, on "any session" or
  "did event X".
- **A5.** Paths: most common screen sequences after a given screen or event.
- **A6.** Filters, date range and compare-to-previous-period on every chart.

### 6.3 Revenue

- **R1. Sources.**
  - App Store Server Notifications V2 are the source of truth for state.
  - SDK purchase reports give the first transaction instantly and the install link.
  - App Store Server API is used for history backfill, status checks and a
    nightly reconcile of missed notifications over the last 7 days.
- **R2. Verification.** Every signed payload is verified to Apple Root CA G3
  (bundled), with bundle ID and environment checked. Client claims are never
  trusted; the server re-verifies SDK-reported JWS.
- **R3. Subscription states:** `trial`, `active`, `grace_period`,
  `billing_retry`, `canceled` (auto-renew off, still in period), `expired`,
  `refunded`, `revoked`.
  - Every V2 notification type and subtype maps to a transition and a ledger
    event: trial start, conversion, renewal, billing issue and recovery,
    cancel and uncancel, upgrade and downgrade, voluntary and involuntary
    churn, refund and refund reversal, revoke, offers, extensions, one-time
    purchases.
- **R4. Correctness.**
  - Idempotent per `notification_uuid`.
  - Applied in `signedDate` order; late notifications are recorded but never
    move state backward.
  - State is re-derived from the latest renewal and transaction info, so it
    converges regardless of arrival order.
  - The state machine is a pure function, tested against fixtures for every
    notification type.
- **R5. Ledger.** An append-only subscription event ledger is the only source
  for revenue charts. Raw notifications are kept forever for reprocessing.
- **R6. Money.**
  - Prices in milliunits plus currency, normalized to USD with the ECB daily rate.
  - Estimated proceeds = gross × (1 − commission rate per project, 15% default).
  - Reconciled proceeds replace estimates once App Store Connect financial
    reports arrive.
  - Family-shared subscriptions count as subscribers but not revenue.
- **R7. Metrics** (defined in `docs/metrics.md`):
  - MRR with new, expansion, contraction, churn and reactivation movement
  - active subscriptions, active trials, trial conversion by cohort week
  - subscriber churn (voluntary vs involuntary), revenue churn, refund rate
  - realized LTV per install cohort at day 7/30/90/180/365
  - ARPU, ARPPU, lifetime purchases
- **R8. Customers view.** Search by original transaction ID or install ID. Each
  shows one timeline of ledger events, analytics events and crashes.

### 6.4 Users and downloads

- **U1.** From the SDK: new installs, DAU/WAU/MAU, stickiness, version
  adoption, OS and device mix, country, language.
- **U2.** From App Store Connect (Analytics Reports and Sales APIs, daily pull,
  ~48 h lag): downloads (first-time vs redownloads), proceeds, and any
  report Apple already provides that we want next to our own data.
- **U3.** Downloads vs installs that opened the app, side by side.

### 6.5 Crashes and errors

- **C1. Capture.**
  - MetricKit crash, hang, CPU and disk-write diagnostics, delivered on next launch.
  - Out-of-memory exits inferred from `MXAppExitMetric` counts.
  - Non-fatal `Beacon.capture(error)` with call stack and breadcrumbs.
  - No custom signal handlers in v1 (KSCrash is the fallback if instant
    delivery is ever needed).
- **C2. dSYM upload.** `beacon upload-dsym --project <id> --token … *.dSYM`
  from an Xcode build phase or CI. Files are stored by debug ID.
- **C3. Symbolication** with the `symbolic` crate: function, file and line,
  inlined frames, Swift demangling. Apple framework frames show image name
  and offset only.
- **C4. Missing symbols.** Crashes without a matching dSYM show a banner with
  the exact UUID. They are re-symbolicated automatically when the dSYM arrives.
- **C5. Grouping.** Fingerprint = kind + exception type + top 3 in-app
  function names. Issues track first and last seen, versions, event and
  install counts, status (open, resolved, ignored, regressed).
- **C6. Regressions.** A resolved issue reopens when it recurs in a version at
  or above the one it was resolved in.
- **C7. Revenue impact.** Each crash event is stamped with whether the install
  was paying, so "% of affected users paying" is a cheap query.
- **C8. Metrics.** Crash-free sessions and users per version, hang rate,
  launch time p50/p90.

### 6.6 Alerts

- **AL1.** Rules per project: new issue, regression, crash-free rate below a
  threshold, crash spike (last hour > 5× trailing average), revenue anomaly
  (daily revenue or new trials far below the trailing average), Apple
  notifications stopped arriving.
- **AL2.** Channels: email (SMTP) and webhook.

### 6.7 Dashboard

Server-rendered pages with a project switcher, environment toggle, date range
and compare option everywhere.

1. **Overview:** MRR, active subscriptions, trials, 30-day revenue, new
   installs, DAU, crash-free users, each with a sparkline. Live "today" strip
   and alerts at the top.
2. **Revenue:** MRR waterfall, gross vs proceeds, subscriptions and trials,
   conversion, churn, refunds, breakdowns by product, offer and storefront,
   LTV cohort grid.
3. **Customers:** per-install timeline (R8).
4. **Users:** installs, active users, retention, versions, devices, countries,
   downloads.
5. **Events:** explorer, live stream, definitions.
6. **Funnels** and **Paths.**
7. **Crashes:** issue list, issue detail (stack, breadcrumbs, version
   histogram, devices, % paying), missing dSYMs.
8. **Performance:** launch time, hangs, memory, disk writes per version.
9. **Settings:** projects, Apple keys and webhook URL (with "send test
   notification" and last-received status), tokens, members, alerts,
   retention, data export.

### 6.8 Access and security

- **AC1.** First run prints a one-time setup token. The owner signs up with a
  passkey, or a password (argon2id) with optional TOTP. Members are invited by
  email magic link. Roles: owner, admin, member, viewer.
- **AC2.** Server-side sessions, HttpOnly/Secure/SameSite=Lax cookies, CSRF
  protection on forms and htmx requests.
- **AC3.** Machine credentials, all hashed or encrypted, all rotatable:
  - ingest key (public, write-only, one project)
  - dSYM upload token (CI secret)
  - read API token (scripts, widgets)
  - webhook path secret (App Store Connect URL)
  - App Store `.p8` key (AES-256-GCM, master key in env)
- **AC4.** Ingest is rate-limited per key and per hashed IP, with body caps
  (batch 1 MB, diagnostics 5 MB, dSYMs 60 MB).

### 6.9 Deployment and operations

- **O1.** `docker compose up` with `caddy`, `beacon`, `postgres` and a nightly
  `backup` job. An `install.sh` prompts for domain and email, generates
  secrets and prints the owner setup URL.
- **O2.** Backups: nightly `pg_dump` plus dSYM tarball, uploaded off the
  server (S3-compatible, e.g. R2 or B2), 14-day rotation, a tested restore
  procedure.
- **O3.** Upgrades: `docker compose pull && docker compose up -d`. Migrations
  run on start, forward-only, checked in CI against the previous release.
- **O4.** Health: `/healthz`, `/readyz`, structured JSON logs, an internal
  status page (queue depth, ingest rate, job failures), and a dead-letter view.
- **O5.** Sizing target: 2 vCPU / 4 GB / 40 GB handles all our apps.

---

## 7. Technical approach

| Part | Choice |
|---|---|
| Server | Rust: `axum`, `tokio`, `sqlx`, one static binary with subcommands (`serve`, `migrate`, `admin`, `upload-dsym`, `backup`) |
| Database | PostgreSQL 17; events partitioned by month; daily rollups. ClickHouse for events only if Postgres stops coping |
| Jobs | Postgres queue (`SELECT … FOR UPDATE SKIP LOCKED`) with retries and dead-letter. Ingest stores raw payloads and returns `202`; heavy work runs in jobs |
| Symbolication | `symbolic` crate (MIT), in-process |
| Apple | JWS verification with `jsonwebtoken` + `x509-parser`/`rustls-webpki`; App Store Server API and App Store Connect API clients |
| Geo | Offline IP→country/region database (DB-IP Lite or MaxMind GeoLite2), refreshed monthly |
| Dashboard | `askama` templates + htmx + uPlot, served by the same binary; JSON API underneath |
| Auth | `webauthn-rs`, `argon2`, `tower-sessions`, `lettre` |
| Proxy | Caddy 2, automatic HTTPS |

```
iOS app (SDK) ─────────────┐
Apple Server Notifications ┤ HTTPS
CI dSYM uploads ───────────┤
                           ▼
                Caddy → beacon serve
                         ├─ ingest  /v1/…
                         ├─ dashboard and JSON API
                         └─ jobs: symbolicate, apply notifications, reconcile,
                                  ASC pulls, rollups, alerts, retention cleanup
                           ▼
                      PostgreSQL ── nightly backup → off-server storage
```

Repository: `server/` (Cargo workspace: core, db, ingest, apple, revenue,
analytics, crashes, auth, web, jobs), `sdk/swift/` (package plus an example
app), `deploy/` (compose, Caddyfile, install.sh), `docs/`.

---

## 8. Milestones

Each one ends with the stack running and Remeli sending to it in sandbox.

| # | Milestone | Done when |
|---|---|---|
| M0 | Skeleton | Cargo workspace, Swift package, compose + Caddy, `/healthz`, migrations, owner passkey setup, project and ingest key creation, `install.sh` works on a fresh VPS |
| M1 | Analytics | SDK start/track/screen/sessions/transport; `/v1/batch`; installs, sessions, events, rollups, geo lookup; Overview, Users, Events pages; Remeli sends its events |
| M2 | Revenue | Notifications + verification, state machine, ledger, purchase link and backfill, Server API client, nightly reconcile, FX; Revenue and Customers pages; sandbox checklist passes |
| M3 | Crashes | MetricKit capture, `capture(error)`, dSYM upload, symbolication, grouping, regressions, alerts; a fixture crash symbolicates end to end |
| M4 | Funnels, retention, paths, App Store Connect | Funnels, retention grids, paths, cohort LTV, ASC pulls, downloads vs installs, Performance page |
| M5 | Hardening | Backup and restore drill, retention cleanup, deletion endpoint, rate limits, read tokens, docs; rolled out to pricelet, trakk, otterdays |

## 9. Testing

- Revenue state machine: table-driven tests for every notification type with
  real sandbox fixtures, plus property tests for out-of-order and duplicate
  delivery. JWS verification against Apple's test chain and tampered payloads.
- Metrics: fixture datasets with hand-computed MRR, churn, conversion and LTV.
- Crashes: fixture app with a known crash → dSYM + MetricKit payload →
  expected frames and fingerprint; Swift demangling and inlined frames.
- Ingest: validation, PII guard, batch dedup, rate limits, geo lookup with
  the IP discarded.
- SDK: Swift Testing for queue, persistence, batching, retry, opt-out,
  breadcrumbs, with a stub `URLProtocol`.
- End to end: test compose stack + example app in a simulator, dashboard
  numbers checked.
- Apple sandbox checklist: trial → convert, cancel, billing retry, refund,
  test notification.
- CI: `cargo fmt/clippy/test`, `swift test`, image build, migration check.

## 10. Risks and open questions

- **MetricKit delivers on next launch;** crashes from users who never reopen
  the app are lost. Acceptable; KSCrash is the fallback.
- **Apple API drift.** Keep raw payloads forever and decoders tolerant of
  unknown fields and types.
- **Proceeds are estimates** until App Store Connect financial reports
  arrive; per-storefront VAT is later.
- **Install ID resets on reinstall,** undercounting returning users. A
  deliberate privacy trade-off.
- **IP geo accuracy:** VPNs and iCloud Private Relay skew country. Show the
  `Locale` region next to it where they differ.
- **Name:** "Beacon" is a placeholder.
