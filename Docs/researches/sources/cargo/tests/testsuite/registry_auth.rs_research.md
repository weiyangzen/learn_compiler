# Research: sources/cargo/tests/testsuite/registry_auth.rs

## Purpose
This file targets authentication behavior for Cargo registries, with emphasis on alternate registries, sparse HTTP index auth, registry API auth, environment-based credentials, asymmetric token support behind `-Zasymmetric-token`, login flows, duplicate-index detection, and log redaction. It verifies both success cases and the exact failure guidance Cargo prints when tokens are missing, malformed, or rejected.

## Important APIs/data structures
- `RegistryBuilder` is the main fixture builder. The tests combine `.alternative()`, `.auth_required()`, `.http_index()`, `.http_api()`, `.no_configure_registry()`, `.no_configure_token()`, and `.token(...)` to model different registry auth setups.
- `Token` from `cargo_test_support::registry` is central for switching between plaintext credentials and RFC/asymmetric key forms.
- `make_project()` synthesizes a package whose dependency comes from the `alternative` registry, giving all tests a consistent consumer graph.
- The local `cargo(p, s)` helper wraps `p.cargo(s)` and injects nightly masquerading, `-Zasymmetric-token`, and global credential-provider configuration. That means most tests are verifying auth behavior under the new credential-provider path rather than legacy token loading alone.
- `assert_e2e()` is used in `token_not_logged()` to compare a redacted trace log while allowing flexible omission of unrelated lines via the `str!` ellipsis pattern.

## Control flow
- The file starts by defining the `cargo(...)` helper, then `make_project()`, which publishes `bar` to an alternate registry and returns a simple binary crate that depends on it.
- Early tests cover the baseline path split: auth-required registry without a configured provider should fail immediately, while standard HTTP index/API cases should succeed when the helper-provided credential provider and/or configured tokens are present.
- The middle block focuses on credential sourcing: explicit registry config through environment variables, plaintext token env vars, asymmetric secret-key env vars, subject mismatches, invalid secrets, and the difference between missing token and rejected token behavior for sparse index versus crate download endpoints.
- Later tests validate user workflows and diagnostic edge cases: anonymous `--index` access to an auth-required registry, `cargo login --registry ...`, logging in when a token already exists, duplicate configured registries sharing one index URL, and redaction of `Authorization` headers in debug logs during publish.

## Dependencies
- Internal testsuite dependency: `crate::prelude::*`.
- Test harness types: `Execs`, `Project`, `project()`, `Package`, `RegistryBuilder`, and `Token`.
- Output matching support: `cargo_test_support::str` and `cargo_test_support::compare::assert_e2e`.
- The tests depend on the credential-provider string `cargo:paseto cargo:token` and on the nightly-only asymmetric token feature flag being recognized by the harness.

## Integration points
- Exercises Cargo's registry credential lookup order across config files, registry-specific environment variables, and secret-key-based asymmetric token generation.
- Exercises the split between index access and crate download access; the file has distinct assertions for failures on `/index/config.json` versus `/dl/.../download`.
- Exercises CLI UX for `cargo login`, including alternate registry selection and duplicate-index detection across configured registries.
- Exercises Cargo's logging layer by ensuring debug HTTP traces redact auth headers even when publishing and downloading from auth-required registries.

## Risks
- Many tests assert exact wording for auth guidance, including when Cargo suggests `cargo login --registry alternative` versus an environment variable. UX changes can cause widespread churn here.
- The helper always enables nightly masquerading and the asymmetric token feature, so future changes in feature-gating or credential-provider defaults could invalidate the baseline assumptions of the whole file.
- Duplicate-index detection relies on canonicalized index URL formatting; subtle changes in URL normalization could alter the failure mode or message.
- `token_not_logged()` is intentionally trace-heavy and depends on a count of authorization-bearing log lines. Logging backend changes or altered retry/verification behavior could break that count without an auth regression.

## Test/build signals
- Success signals are clean `build` and `login` runs against auth-required alternate registries under multiple credential sources.
- Failure signals are explicit `with_status(101)` stderr snapshots for missing provider, missing token, wrong token, incorrect bearer formatting, invalid asymmetric credentials, anonymous auth-required access, and duplicate index configuration.
- The strongest security signal is `token_not_logged()`, which inspects the full trace log, asserts that every captured authorization line contains `REDACTED`, and confirms the raw token string never appears.
