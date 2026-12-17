# Code Belaraby Production Readiness Audit

**Audit date:** 2026-08-14  
**Scope:** repository at the audited revision, safe local verification, and read-only production-access checks.  
**Production changes:** none.

## 1. Executive Verdict

**BLOCKED — INSUFFICIENT ACCESS**

The source code and local verification are in good shape: the frontend production build and TypeScript check pass, the backend imports, and all 75 backend automated tests pass using an isolated audit database.  However, no public frontend or API production URL is present in the repository configuration, and the reachable Coolify management host returned HTTP 503 for both `/` and `/api/v1/applications`.  Therefore the two named production applications, their deployment state, logs, domains, certificates, runtime environment, storage, and live browser/API behavior could not be verified.

This is not evidence that either application is down; it is an access and discoverability blocker.

## 2. Environment

| Component | Confirmed implementation | Live status |
|---|---|---|
| Frontend | Next.js 16.3.0 / React 18 / TypeScript / Tailwind | Not verified |
| Backend | FastAPI / SQLAlchemy / Alembic / Uvicorn | Not verified |
| Database | PostgreSQL 15 in the production Compose design; SQLite only in local/CI test configurations | Not verified |
| Cache | Redis 7.2 in the production Compose design | Not verified |
| Deployment | Coolify apps `code-belaraby-frontend-ssh` and `code-belaraby-backend-ssh`, branch `main` | Control-plane access failed (HTTP 503) |
| Storage | Private receipt store: Supabase when configured, otherwise mounted local private volume | Not verified |
| Video | Cloudflare Stream or Bunny Stream signed playback; mock provider refused outside dev/test | Not verified |

Architecture:

```text
Browser
  -> Next.js frontend
  -> /api/v1 reverse proxy or configured backend origin
  -> FastAPI API
  -> PostgreSQL + Redis + private receipt storage
  -> Cloudflare Stream/Bunny Stream, execution provider, optional SMTP/SMS
```

## 3. Build Results

| Check | Command | Result |
|---|---|---|
| Frontend dependency install | `npm ci` | PASS |
| TypeScript | `npx tsc --noEmit --incremental false` | PASS |
| ESLint | `npm run lint` | PASS with 76 warnings |
| Frontend production build | `npm run build` | PASS |
| Frontend production dependency audit | `npm audit --omit=dev --audit-level=high` | PASS: 0 vulnerabilities |
| Backend dependency install | `python -m pip install -r requirements.lock -r requirements-dev.lock` | PASS |
| Backend syntax/import | `python -m compileall -q app`; `python -c "import app.main"` | PASS |
| Backend tests | `python -m pytest -q` with isolated SQLite audit DB | PASS: 75 passed |
| Migration graph | `python -m alembic heads` | PASS: `003_money_and_enrolment` is the single head |
| Production Compose syntax | `docker compose -f docker-compose.yml -f docker-compose.production.yml config --quiet` with non-secret placeholders | PASS |
| Python dependency audit | `pip-audit` | NOT TESTED: audit executable is not installed in this local runtime |
| Playwright | not run against production | NOT TESTED: no reachable production URL; existing tests contain data-mutating scenarios |

The local Python runtime reports unrelated host-package dependency conflicts after install; this is a shared tooling-environment issue, not an application test failure.

## 4. Deployment

| Item | Result |
|---|---|
| Named Coolify applications discovered from source | PASS (`docs/DEPLOYMENT.md`) |
| Coolify control plane reachable with supplied local session artifact | FAIL: HTTP 503 on 2026-08-14 |
| Latest deployment, health, logs, restart count, ports, domains, environment availability | NOT TESTED: Coolify unavailable and no public domain supplied |
| HTTPS/TLS certificate | NOT TESTED: no production domain supplied |
| Frontend-to-backend reachability | NOT TESTED |
| Backend-to-database/storage reachability | NOT TESTED |
| Persistent production volumes | NOT TESTED live; Compose design declares PostgreSQL, Redis, receipt, public-assets, and backup volumes |

## 5. Test Summary

| Measure | Count |
|---|---:|
| Executed automated backend tests | 75 |
| Passed | 75 |
| Failed | 0 |
| Production API/browser tests executed | 0 |
| Blocked/Not tested production areas | deployment, API, browser, auth flows, RBAC live matrix, payments, email, video, persistence, logs, TLS, backups |

## 6. Functional Testing

| ID | Module | Test case | Expected | Actual | Status |
|---|---|---|---|---|---|
| F-01 | Health | `/health`, `/ready` behavior | health and readiness semantics | Covered by local test suite | PASS (local) |
| F-02 | Authentication | login, invalid/expired session, reset session revocation | authenticated session and denial on invalid session | Covered by local tests | PASS (local) |
| F-03 | RBAC | student/instructor denied admin functions | API enforcement, not UI-only | Covered by local tests | PASS (local) |
| F-04 | Enrolment/lessons | locked lessons and progression | no content bypass | Covered by local tests | PASS (local) |
| F-05 | Payment | duplicate approval and paid amount checks | idempotent approval and correct enrolment | Covered by local tests | PASS (local) |
| F-06 | Uploads | extension, magic bytes, size, ownership | harmful/invalid input rejected | Covered by local tests | PASS (local) |
| F-07 | Production UI | homepage, RTL, assets, navigation, console/network | normal browser behavior | No production URL available | NOT TESTED |

## 7. API Testing

The discovered route groups are `auth`, `courses`, `lessons`, `payments`, `quizzes`, `videos`, `execution`, `dashboard`, `admin`, `settings`, and health endpoints.  Direct live calls were not possible.

| Method | Endpoint | Test | Expected | Actual | Status |
|---|---|---|---|---|---|
| GET | `/health` | public liveness | 200 | Covered locally | PASS (local) |
| GET | `/ready` | dependency readiness | 200 or 503 | Covered locally | PASS (local) |
| POST | `/api/v1/auth/login` | valid/invalid authentication | 200/401 | Covered locally | PASS (local) |
| GET | `/api/v1/admin/metrics` | student denied | 403 | Covered locally | PASS (local) |
| POST | `/api/v1/payments/admin/review` | instructor denied | 403 | Covered locally | PASS (local) |
| POST | `/api/v1/payments/upload-receipt` | file validation/ownership | 400/403/409 as appropriate | Covered locally | PASS (local) |
| GET | `/api/v1/videos/token/{video_id}` | entitlement before signed playback | 401/403 unless entitled | Covered locally | PASS (local) |
| Any | all discovered routes | live status, JSON, malformed inputs, CORS, real authorization | endpoint-specific | No production API URL | NOT TESTED |

## 8. Security Findings

| Finding | Severity | Evidence | Recommendation |
|---|---|---|---|
| Live production cannot be audited | HIGH | No production public URL in source; Coolify management host returned HTTP 503 | Restore Coolify access and provide the frontend/API domains or a read-only Coolify account. Then rerun live health, TLS, logs, auth/RBAC, storage and browser checks. |
| Production runtime configuration is unverified | HIGH | The local `.env` uses localhost URLs; production configuration is only an example and Coolify is the source of truth | In Coolify, verify `NEXT_PUBLIC_API_URL` is `/api/v1` or a real HTTPS API URL, `BACKEND_INTERNAL_URL` is correct if used, and all secrets/providers are configured. Do not copy local `.env` values. |
| Receipt upload buffers before size rejection | MEDIUM | `backend/app/api/v1/payments.py:72-76` calls `await file.read()` before checking 5 MiB | Enforce request body limits at Coolify/Traefik and stream or bounded-read uploads server-side. Keep the existing 5 MiB validation. |
| Supply-chain audit not executed locally | LOW | `pip-audit` is not available in this environment | Run the CI `pip-audit -r backend/requirements.lock` job or install it in a disposable audit virtualenv. |
| UI lint quality debt | LOW | `npm run lint` exits 0 with 76 warnings, including React effect/ref warnings | Triage and fix state-in-effect/ref-during-render warnings first; they can cause avoidable rerenders or stale UI behavior. |

No committed `.env` or Coolify cookie artifact was found by `git ls-files`; only environment examples are tracked. No secrets are reproduced in this report.

## 9. Browser / Console Errors

No production browser console or network data was collected because no production frontend URL was available. Local code contains generic `console.error` calls in UI error paths; no secret-bearing console logging was identified in the source scan.

## 10. Production Risks

1. Operations visibility is insufficient while Coolify returns 503 and public domains are undocumented.
2. A deployment could accidentally use the local localhost API settings unless Coolify environment values are independently verified.
3. Restore capability is unproven: a local named-volume backup worker and restore scripts exist, but off-host replication, Coolify backup configuration, and a successful restore drill were not evidenced.
4. Current E2E tests are not production-safe: several tests register users, create orders, upload receipts, approve payments, mutate progress, and log out sessions.

## 11. Required Fixes

### P0 — Must fix before production

- Restore access to Coolify or provide a least-privilege read-only audit account and the real frontend/API domains. Confirm the two named services are healthy and deploy the intended verified revision.
- Verify Coolify production variables use an HTTPS/relative API route and do not use localhost.

### P1 — Important

- Add explicit request-size limits at the edge and convert receipt validation to bounded/streamed reads.
- Add a production-safe Playwright project containing only read-only anonymous checks and safe unauthenticated authorization checks; keep state-changing tests staging-only.
- Demonstrate a backup restore into an isolated environment and document RPO/RTO and off-site backup ownership.

### P2 — Recommended improvements

- Resolve the 76 frontend ESLint warnings, prioritizing React effect/ref diagnostics.
- Run and retain dependency-audit evidence for the exact deployed commit.
- Replace deprecated `datetime.utcnow()` and Pydantic `Field(..., env=...)` usage before their upstream removals.

### P3 — Nice to have

- Publish a non-sensitive operations runbook listing health URLs, escalation contacts, domain ownership, and the read-only audit procedure.

## 12. Final Decision

**BLOCKED — INSUFFICIENT ACCESS.** Local quality gates pass, and the repository implements meaningful authorization, upload, signed-video, session, and migration controls. A production readiness decision cannot be made until the live Coolify applications and their actual domains are reachable for read-only validation.
