# Security Policy

## What this repository is

`thoroughcare/vue2` is ThoroughCare's pinned fork of **Vue 2.7.16**, consumed as the
`vue` dependency of the main ThoroughCare application. Vue 2 reached **end of life on
2023-12-31** and receives no upstream security fixes, so security-relevant patches are
carried here instead.

**Provenance chain:**

```
vuejs/vue @ v2.7.16          upstream, end-of-life
  └─ lastboy/vue2            third-party fork; origin of the CVE-2024-9506 patch
       └─ thoroughcare/vue2  this repo; builds + tags consumable releases for our app
```

This fork tracks `lastboy/vue2` as its `upstream` remote. ThoroughCare's own contribution
is limited to building the `dist/` artifacts and tagging consumable releases
(`v2.7.16-tcare.N`); the security patches themselves originate upstream. Note that
`lastboy/vue2` is an individual's fork with no support commitment — if it goes inactive,
patch sourcing becomes ThoroughCare's responsibility (see "Adding a new patch").

## Base version and package identity

- **Base:** Vue `2.7.16`.
- **Current release tag:** `v2.7.16-tcare.1`.
- **`package.json` `name` / `version`:** `@lastboy/vue2` / `6.4.5` — inherited from the
  upstream fork and **not meaningful**.

  > ⚠️ **Scanner blind spot.** Because the consuming app installs this via a git URL that
  > resolves to version `6.4.5`, downstream vulnerability scanners (Dependabot,
  > `yarn audit`) cannot match it against `vue` advisories — a new Vue 2 CVE would be
  > silently invisible. Detection is therefore **manual**; the consuming repo's
  > `docs/tech-debt.md` tracks the scheduled OSV-watch that closes this gap by querying
  > `vue@2.7.16` explicitly.

## Patches carried

| CVE | Description | Status | Verify |
|-----|-------------|--------|--------|
| CVE-2024-9506 | ReDoS in `parseHTML` | Patched | `pnpm test:patch` (`node test/patch-test/test-runner.js`) |

### Scope — what this fork does NOT cover

This fork patches the **`vue`** package only. It does **not** patch the separately
published `vue-template-compiler`, which the consuming app also depends on and which
carries **CVE-2024-6783** (XSS via prototype pollution). In our usage that CVE is
build-time only — SFCs are precompiled, with no runtime compilation of untrusted
templates — and it is tracked in the consuming repo's `docs/tech-debt.md`.

## Adding a new patch (release procedure)

1. **Source the fix.** Prefer cherry-picking from `upstream` (`lastboy/vue2`); otherwise
   adapt the corresponding fix from Vue 3 (`vuejs/core`). The Vue 2 line has no official
   fix.
2. **Prove it.** Add or extend a patch test under `test/patch-test/` demonstrating the
   vulnerability is closed, and confirm `pnpm test:patch` passes.
3. **Build & tag.** Rebuild `dist/` and bump the release tag to `v2.7.16-tcare.<N+1>`.
4. **Roll out.** In the consuming app, update the git ref in `package.json` and
   `yarn.lock`, then run the full JS test + regression suite before merging.
5. **Record it.** Note the CVE and the decision in the consuming repo's
   `docs/tech-debt.md` / `docs/decision-log.md`.

## Reporting a vulnerability

Report suspected vulnerabilities to the ThoroughCare engineering team through internal
security channels — not a public GitHub issue. Because this is an end-of-life runtime,
weigh each report against the Vue 3 migration tracked in the consuming application.
