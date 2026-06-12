# Research: sources/cargo/tests/testsuite/path.rs

## Purpose
This file validates Cargo's handling of path dependencies, including normal local dependencies, dev-dependency visibility, rebuild/freshness behavior, path override config, unstable `path-bases`, workspace interactions, cycle detection, and deep error reporting. It acts as a long-form regression suite for local-source resolution rather than remote registries.

## Important APIs/Data Structures
- `project()`, `basic_manifest`, `basic_lib_manifest`, and `main_file` build synthetic workspaces and crates with nested local layouts.
- `sleep_ms` and filesystem timestamp manipulation are used to force or avoid recompilation based on mtime-driven freshness logic.
- `cargo_test_support::paths` and `std::fs` are used for config placement, target-dir movement, and override setup.
- `.cargo/config.toml` `paths = [...]` and `[path-bases]` tables are key data sources exercised by the suite.
- `p.cargo(...)` plus stderr/stdout assertions capture both successful compile graphs and precise error chains.

## Control Flow
The file starts with basic path dependency compilation: nested local dependencies, root dev-dependencies that should not be available to normal `check`, and transitive dev-dependencies that should remain ignored in normal builds. It then moves into freshness behavior, showing when edits to the root crate, a transitive dependency, or nested source trees should or should not trigger rebuilds. A large middle section covers unstable `path-bases`: gating on nightly, base lookup from config, built-in `workspace` base behavior, invalid base names, missing base definitions, and self-dependency cycles created through base resolution. The later tests shift to path override semantics through `.cargo/config.toml`, path dependencies with build scripts, dev/test build separation, alternate target-dir behavior, invalid path dependencies in workspaces with lockfiles, deep dependency-chain errors, tricky cycle detection, and same-name/different-version path packages updating correctly when one version changes.

## Dependencies
- `crate::prelude::*` provides the test harness and command assertion helpers.
- `std::fs` is needed for direct directory renames, config writes, and filesystem setup.
- `cargo_test_support::registry::Package` appears only where registry interaction is needed alongside path dependencies.
- `cargo_test_support::{sleep_ms, t}` support timing-sensitive rebuild tests and fallible fs operations.
- Nightly-only `path-bases` behavior is tested via `masquerade_as_nightly_cargo(&["path-bases"])`.

## Integration Points
- Resolver and source-loading logic for `path = ...` dependencies.
- Cargo fingerprinting and incremental freshness, especially for nested path graphs.
- Config-driven path overrides via `.cargo/config.toml` `paths`.
- Unstable manifest parsing and config lookup for `[path-bases]`.
- Workspace root discovery, inherited dependencies, and `CARGO_TARGET_DIR` interaction with member builds.
- Diagnostic rendering for missing manifests, invalid paths, deep error chains, and cycle reports.

## Risks
- Rebuild tests rely on mtimes and explicit sleeps, which are historically sensitive across platforms and filesystems.
- The file mixes stable path behavior with unstable `path-bases`; regressions can come from either parser gating or runtime resolution.
- Override tests can mask real resolver behavior if config precedence changes unexpectedly.
- Cycle and deep-path tests are guarding against failure modes that previously produced confusing errors or worse, stack overflows.
- Same-name path crates with version changes are easy to mishandle if package ID identity or lockfile refresh logic changes.

## Test/Build Signals
- Many tests assert exact compile ordering (`baz`, then `bar`, then root), which acts as a signal for correct dependency graph construction.
- Freshness checks compare first-build output with second-build no-op output or limited recompilation output.
- Error tests assert multi-layer `Caused by:` chains, useful for verifying Cargo keeps contextual provenance while descending path graphs.
- `path-bases` tests distinguish gated parse failures from successful nightly builds, signaling feature-flag enforcement.
- Workspace and target-dir tests verify that only the intended member rebuilds and that outputs stay in the chosen target directory.
