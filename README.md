<div align="center">

# Sponsor Activation

**A match-day sponsor campaign app where a coupon is issued once per fan account, only after a video and a sponsor link, and redeemed exactly once at the counter.**

[Read the engineering case study →](https://vvhuy298.github.io/sponsor-activation/)

![10 parallel redeems, 1 winner: regression checks on local Postgres](https://img.shields.io/badge/10%20parallel%20redeems-1%20winner%20%C2%B7%20regression%20checks-eb6c36?style=flat-square)
![20 claims against a cap of 5, 5 coupons: regression checks on local Postgres](https://img.shields.io/badge/20%20claims%2C%20cap%205-5%20coupons%20%C2%B7%20regression%20checks-2d3142?style=flat-square)
![Test count 1,086, recorded on 3 Sep 2026](https://img.shields.io/badge/test%20count-1%2C086%20%C2%B7%203%20Sep%202026-2f6f4e?style=flat-square)

</div>

---

**Status:** Verified locally; cloud rollout and venue testing were still open at my last commit.

**My role:** My part: the schema, the issue, redeem and invalidate functions, the abuse limits, the audit design, the CI and deploy workflows and the specification set (55 of 97 migrations, Not verified). The team's part: a second engineer extended the product from October 2026, with team scoping, surveys, password sign-in and batch redemption. The full breakdown is in [the case study](https://vvhuy298.github.io/sponsor-activation/#role).

> This repository is the public write-up of a system I worked on for a sports club's sponsor campaigns. I designed and wrote the data model, the coupon and abuse-control logic and the specifications, and a second engineer extended the product after October 2026. Source code, customer and sponsor details are not published. The system was verified locally; the cloud rollout and venue tests were still open at my last commit.

## What the campaign had to get right

A fan watches a sponsor video, opens the sponsor's link, signs in with an emailed six-digit code and receives a coupon worth JPY 500 by default, capped at 200 per sponsor. Staff redeem it at the counter by QR code or a six-digit code. Three constraints shape the design. Video completion, link clicks and session identity all come from an untrusted browser. Up to about 2,000 fans can share one venue network address (Design target). Counter staff share phones and one login.

## The approach

Every write goes through a thin route that derives the actor from a server-side cookie, so browsers never talk to the database directly. Issuing and redeeming each run inside a single Postgres function.

<p align="center"><img src="docs/diagrams/architecture.png" alt="Architecture: fans and staff reach Next.js routes over HTTPS; the routes call Postgres functions with a service role, use a managed auth service for email codes delivered by a mail relay, and sign upload URLs for object storage." width="100%"></p>

| | |
|---|---|
| **Issue function** | One transaction locks the session and account rows, binds the session to the first claiming account, checks that a link click follows the video completion, and raises the sponsor counter with the cap in the WHERE clause. |
| **Redeem statement** | A single conditional update with a date and status guard handles both fan self-use and staff redemption on the same row. Only one request updates the row. A concurrent request affects zero rows and the route then reports why. |
| **Identity pricing** | Creating a new anonymous session costs quota. A refused session row is deleted and the counter is kept. |
| **Abuse limits** | Email-code quotas per client and email, quota ceilings sized for a shared venue address (Design target), HMAC-named buckets so no address is stored. |
| **Audit** | Append-only audit table with an insert trigger that rejects restricted personal-data keys such as `ip`, `email` and `token` in the metadata. The state change, event and audit row execute in one statement. |

## Claim flow

<p align="center"><img src="docs/diagrams/claim-flow.png" alt="Claim flow: video start, completion, sponsor link, email code, then one issue transaction that returns a coupon, nothing, or a refusal." width="100%"></p>

## Coupon states

<p align="center"><img src="docs/diagrams/coupon-states.png" alt="Coupon states: issued, used by exactly one actor, invalid by manager action with a reason, reinstated by a manager, and expired derived from the JST date." width="100%"></p>

## Design decisions

| Decision | Instead of | Why |
|---|---|---|
| Coupon belongs to a signed-in account | Browser session ID | Session IDs are free to mint. An account is the identity a coupon can follow across devices. |
| Cap in the counter update's WHERE clause | Check in the route, then insert | Check and write become one operation, so parallel claims cannot overshoot. |
| Delete the refused session row, keep the counter | Roll back with an exception | A rollback undoes the increment and nobody is ever throttled. |
| Return the count from the same upsert | Read, verify, then increment | Parallel requests read the same count and slip past the attempt limit together. |
| Remove the sponsor PIN | Keep patching its lockout | Four migrations on one lockout counter, each fixing a hole left by the one before, and a signed-in role already identifies the actor. |
| Count distinct `used` events minus invalid coupons | Count `status = 'used'` | A reinstate would erase real redemptions from the sponsor report. |

## Engineering highlights

- A claim requires a `view_end` event followed by a `cta_click` for the exact link, plus at least `min(70 s, 80% of the video)` (Design target) since the earliest `play_start`, and it fails closed. The 70 s ceiling is the specification's value for a 90 s video. The 80% rule keeps a short video from making the gate unreachable.
- A trigger makes the session-to-account binding immutable, so one video view cannot fund many coupons on one phone.
- Discount, minimum purchase and terms are copied onto the coupon at issue, because an early review showed that editing a sponsor's discount would otherwise rewrite coupons already issued.
- Fallback codes use three random bytes, reject values of 16,000,000 and above, take the rest modulo 1,000,000, and rely on an advisory lock and a unique constraint as the last guard.
- Reporting and quota limits: the report labels funnel numbers as sessions rather than unique fans, and the case study documents what the quotas do not stop.

## Tests and what they cover

On 3 September 2026 the suite had 931 unit tests, 155 integration tests, 54 local browser tests, 16 production-mode browser tests and 12 device-matrix checks (Test count, historical snapshot). I did not re-run them for this write-up. Concurrency tests ran against a local Postgres instance: 20 claims against a cap of 5, 10 staff redeems of one coupon, a fan against staff, two sessions of one account and 20 replays of a completion (Regression checks). Migration round trips are covered by 20 test files (Test count), 18 of which I added first.

## Stack

`Next.js (App Router)` · `TypeScript` · `Zod` · `PostgreSQL` · `Supabase Auth, RLS and Storage` · `Vitest` · `Playwright` · `GitHub Actions` · `Vercel`

## Contents

| Path | What |
|---|---|
| [`docs/index.html`](docs/index.html) | The full engineering case study, published with GitHub Pages |
| [`docs/diagrams/`](docs/diagrams) | Diagram images used above |

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
