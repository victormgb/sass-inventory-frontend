<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Inventory SaaS — Frontend (agent notes)

Next.js 16.3.6 (App Router, Turbopack) + React 19 + Tailwind v4. BFF in front of the Laravel API in `../backend`.

## Commands

| Command | Notes |
| --- | --- |
| `npm run dev` | Turbopack dev server |
| `npm run build` | **This is the typecheck** — there is no `typecheck` script |
| `npm run lint` | ESLint flat config |

No test runner and no test suite exist. Node 24 / npm 11.

The Laravel API must be running for anything but static rendering: set `LARAVEL_API_URL` (default `http://127.0.0.1:8000`) in `.env.local`; see `../backend/README.md`.

## Request flow (do not break this)

```
browser --httpOnly cookies--> Next.js server --Bearer + X-Tenant-Slug--> Laravel /api/v1
```

- `lib/api/laravel.ts` is the **only** API client (`import "server-only"`). Add endpoints there, not in components. Base path is `/api/v1`.
- The browser never holds the token and never calls Laravel directly → no CORS config, no client interceptor. Do not move API calls into Client Components.
- Cookies (`lib/auth/constants.ts`): `erp_token`, `erp_tenant` (session), `erp_locale` (language).
- `proxy.ts` (Next 16 renamed `middleware` → `proxy`) only checks that a session cookie exists and that the URL tenant matches it. It does **not** validate the token.
- `lib/auth/require-session.ts` is the real guard: call `requireSession(tenant)` in every `/app/[tenant]` page. It redirects to `/login` and clears the cookies on a 401/403.
- **Never** take the tenant, organization or role from the URL or from a form field — read them from the session (`lib/auth/session.ts`). Laravel stays authoritative on permissions; it answers 403 regardless of what the UI hides.

## Routing

- The directory `app/app/[tenant]` serves the URL `/app/<tenant>`. Route segments are English by design.
- The bare `/app/<tenant>` is a redirect to the dashboard, not a page — keep it so stale links degrade instead of 404ing.
- Private area: `/app/<tenant>/{dashboard,products,sales,sales/[saleId],team,settings}`.

## i18n

- The locale lives in the `erp_locale` cookie, **not** in the URL. This is deliberate: a locale prefix would 404 every already-sent `/invitations/accept?token=...` link. Resolution order: cookie → `Accept-Language` → `es`.
- Every user-facing string goes through `t("dot.path")`. Dictionaries: `lib/i18n/dictionaries/en.ts` (source of truth) and `es.ts`. `Dictionary = typeof en`, so a missing or mistyped key is a compile error — add the key to `en` first, then `es`.
- Server Components/Actions/Route Handlers: `getTranslate()` from `@/lib/i18n/server`. Client Components: `useI18n()` from `@/lib/i18n/provider` (they cannot read cookies). `lib/roles.ts` takes the translator as an argument for the same reason.
- Money is always **USD**; switching language changes separators and date format only (`lib/format.ts`). Dates are formatted in UTC to avoid hydration mismatches.
- A few older actions still return hardcoded Spanish strings — use `t()` for anything new.

## Server Actions and forms

- Actions live in `actions.ts` next to the page; the state shape and initial state live in `state.ts`; client forms use `useActionState(action, initialState)`.
- An action reads the session (`readSession()`), translates (`getTranslate()`), and maps `ApiError` statuses to localized messages: 401/403 → session/role message, 404 → not found, 422 → `state.errors` (Laravel field errors), 429 → throttled.
- `redirect()` throws. Call it **outside** the `try`/`catch` around the API call, or a successful write turns into an error page.
- After a write: `revalidatePath(`/app/${tenant}/...`)`.
- Query strings coming from the user are rebuilt from an allowlist before being put back into a redirect (`products/query.ts`, `SAFE_QUERY` in `products/actions.ts`) — a tampered `return_query` must not become an off-site hop.
- `searchParams` are fully user-controlled: coerce numbers, whitelist sort keys, clamp pagination (`products/query.ts` is the reference).

## Gotchas

- The logo upload is a **Route Handler** (`app/api/organizations/logo/route.ts`), not a Server Action: Server Action bodies cap at 1MB and a large multipart upload would die in the framework before reaching the API. `next.config.ts` sets `bodySizeLimit: "3mb"` — it must stay above Laravel's 2MB limit and be raised together with the backend's `max`/`dimensions` rules, never alone.
- Multipart: never set `Content-Type` by hand (the boundary must survive) and never re-serialize a parsed `FormData` — PHP then sees no file and the upload fails with no obvious cause.
- Next 16: `params` and `searchParams` are Promises (await them); `PageProps<"/app/[tenant]/products">` / `LayoutProps<...>` typed helpers are generated; the middleware file is `proxy.ts`. Read `node_modules/next/dist/docs/` before using an unfamiliar API.
- `next dev` re-adds the `nextjs-agent-rules` block at the top of this file. Leave it in place.
