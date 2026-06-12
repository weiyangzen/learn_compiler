# Research: sources/cargo/tests/testsuite/old_cargos.rs

## Purpose
This file contains manual/ignored compatibility tests that run current fixtures against multiple installed historical Cargo toolchains. It is designed to detect regressions in how old and new Cargo versions interact with evolving manifest and index formats.

## Important APIs/Data Structures
- `tc_process(cmd, toolchain) -> ProcessBuilder`: builds commands for either the current toolchain or `rustup +toolchain`.
- `collect_all_toolchains() -> Vec<(Version, String)>`: enumerates installed toolchains, optionally overridden by `OLD_CARGO`.
- `default_toolchain_is_stable()`: helper for the split-debuginfo collision test.
- `ToolchainBehavior { bar, baz, new_baz_dep }`: records package versions selected by historical Cargo versions.
- Registry fixtures via `Package`, `Dependency`, and `registry::init()`.
- `execs()` and fluent output assertions for manually driven toolchain runs.

## Control Flow
`new_features` is the main compatibility matrix. It publishes packages that exercise namespaced feature syntax, enumerates available toolchains, rewrites config and lockfiles based on version thresholds, runs historical Cargo builds, extracts resolved package versions via `cargo pkgid`, and compares observed behavior against version-dependent expectations. `index_cache_rebuild` verifies that switching between old and new Cargo versions rebuilds stale index caches correctly. `avoids_split_debuginfo_collision` checks that incremental artifacts are not incorrectly shared across toolchains on macOS when split debuginfo is enabled.

## Dependencies
- `crate::prelude::*`, `crate::utils::cargo_exe`
- `cargo::CargoResult`
- `cargo_test_support::{execs, paths, process, project, rustc_host, str}`
- `cargo_test_support::registry::{self, Dependency, Package}`
- `cargo_util::{ProcessBuilder, ProcessError}`
- `semver::Version`
- External `rustup` installation and multiple local toolchains

## Integration Points
This file bridges Cargo's current tests with external toolchain management, older lockfile formats, registry configuration formats, feature-gate evolution, index-cache versioning, and build artifact isolation. It is one of the few tests that explicitly models coexistence between historical and current Cargo binaries.

## Risks
These tests are intentionally ignored because they depend on local environment shape and installed toolchains. They also encode nuanced historical behavior boundaries, so maintenance requires good knowledge of Cargo version history. If run casually in CI, they would be noisy and brittle.

## Test/Build Signals
Signals include per-toolchain version selections, expected historical error messages, explicit lockfile rewrites, output snapshots for old Cargo runs, and a final aggregated failure report that lists mismatches by toolchain. The ignored/manual status is itself an important signal: these are developer diagnostics, not normal CI coverage.
