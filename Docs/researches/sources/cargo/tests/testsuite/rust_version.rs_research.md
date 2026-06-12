# Research: sources/cargo/tests/testsuite/rust_version.rs

## Purpose
This file exercises Cargo’s `rust-version` and MSRV-aware resolution behavior. It covers manifest parsing, linting against the active compiler, dependency compatibility reporting, resolver fallback policy, edition/resolver-v3 defaults, update/check/install behavior, and how Cargo reports incompatible versions across workspaces.

## Important APIs/data structures
- `project()`: creates local manifests with different `rust-version`, `edition`, and dependency shapes.
- `registry::Package`: publishes synthetic registry packages with explicit versions and optional `.rust_version(...)` metadata to drive resolver decisions.
- `cargo_process(...)`: used for `cargo install` scenarios that run outside a single temporary project harness.
- `str![[...]]`: snapshot matcher for lockfile/update diagnostics and compiler-compatibility errors.
- Environment variable `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS`: the key switch used by many tests to force `"fallback"` or `"allow"` behavior.

## Control flow
- The opening tests validate manifest syntax and immediate package-level checks: valid `rust-version`, invalid semver requirements, and edition minimum incompatibility.
- The next group checks runtime/compiler linting: one test covers the root package requiring a too-new compiler, another covers transitive dependencies with excessive `rust-version` values and the recommended remediation text.
- A large middle section builds mini registries with compatible and incompatible versions, then runs `generate-lockfile`, `check`, `tree`, or `update` to observe resolver choices.
- Resolver tests compare two modes: `--ignore-rust-version` chooses the newest semver-compatible packages, while default/fallback mode tries to prefer versions compatible with the package or workspace MSRV and still tolerates “only newer exists” cases.
- Specialized scenarios cover backtracking limits, multiple workspace members with different MSRVs, edition 2024 default behavior, and resolver v3 default behavior. These tests encode precedence: CLI override first, explicit config second, edition/resolver default last.
- Update-specific tests verify that normal `cargo update` respects MSRV fallback, but `update --precise` can intentionally choose a newer incompatible version.
- Install-specific tests demonstrate that `cargo install` ignores the MSRV fallback setting and resolver-v3 MSRV behavior, preserving current install semantics.
- The final reporting test checks that Cargo summarizes the workspace against the lowest applicable rust version and annotates only the incompatible additions.

## Dependencies
- Internal test prelude for command assertions.
- `cargo_test_support::registry::Package` as the main synthetic registry model.
- `crate::utils::cargo_process` for install flows that need a standalone Cargo invocation.
- Standard filesystem removal of `Cargo.lock` in the `check_msrv_resolve` scenario to force re-resolution.

## Integration points
- Manifest parser for `package.rust-version`.
- Resolver policy for registry version selection under MSRV constraints.
- CLI flags `--ignore-rust-version` and `update --precise`.
- Workspace-wide rust-version aggregation, especially with mixed member MSRVs.
- Edition 2024 and resolver `"3"` default semantics.
- Diagnostic generation for incompatibility reporting and update/install messaging.

## Risks
- These tests lock in subtle precedence rules across CLI flags, env config, resolver defaults, and edition defaults; any policy refactor can silently change one branch.
- The resolver tests assume current fallback heuristics, including known non-backtracking behavior in one case, so algorithmic improvements may require snapshot updates.
- Diagnostic text contains actionable hints and version summaries, making the suite sensitive to message wording changes.
- Install behavior is intentionally inconsistent with MSRV fallback; future harmonization efforts would break these expectations.
- Workspace reporting uses the lowest compatible rust version as the summary anchor, which is easy to regress if aggregation strategy changes.

## Test/build signals
- Lockfile/update flows assert `[LOCKING]`, `[ADDING]`, and `[UPDATING]` messages to confirm resolver choice, not just build success.
- `cargo tree` output is used as a structural signal that the selected dependency graph matches the intended versions.
- `check` paths verify whether incompatible dependencies are blocked or allowed, and whether downloads/builds occur for the chosen versions.
- Install tests assert the full install transcript, proving that dependency selection, compilation, and executable installation all proceed despite MSRV config.
- Parse/lint cases rely on exact Cargo error text and exit status `101`, distinguishing configuration failure from compilation failure.
