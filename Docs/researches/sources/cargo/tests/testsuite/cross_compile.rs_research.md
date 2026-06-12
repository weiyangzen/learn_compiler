# Research: sources/cargo/tests/testsuite/cross_compile.rs

## Purpose
This file is the main cross-compilation regression suite for Cargo's tests. It checks that `cargo build`, `run`, `test`, doctests, build scripts, per-package target selection, and linker/config interactions behave correctly when a non-host target is selected.

## Important APIs/Data Structures
- `project()`, `.file(...)`, `.build()`: creates synthetic projects and workspaces with controlled manifests and sources.
- `p.cargo(...)`: constructs Cargo invocations under test, often combined with `--target`, config files, or unstable flags.
- `cross_compile::{alternate, alternate_arch, native, native_arch, unused, requires_target_installed}`: provides canonical target triples used by the harness.
- `cross_compile_disabled()` and `cross_compile_can_run_on_host()`: gate tests when the environment cannot build or execute the alternate target.
- `rustc_host()`: supplies the host target triple for host-target precedence checks.
- `with_stderr_data`, `with_stdout_data`, `with_stderr_contains`: assert the exact command-line shape and phase ordering Cargo emits.
- `per_crate_target_test(...)`: shared helper encoding precedence rules between `default-target`, `forced-target`, and CLI `--target`.

## Control Flow
Most tests follow the same pattern: skip if cross-compilation support is unavailable, synthesize a project with target-sensitive assertions inside Rust code or build scripts, invoke Cargo with a target selection mechanism, and then validate either filesystem outputs or emitted diagnostics. The file then branches into themed clusters: basic target selection, config-driven targeting, per-package target precedence, mixed workspace host/target builds, linker propagation, test/doctest execution on cross targets, build-script host-vs-target routing, target-scoped dependencies and metadata, and unstable host-config interactions.

## Dependencies
- `crate::prelude::*` for the test harness macros and command assertions.
- `cargo_test_support::{project, basic_manifest, basic_bin_manifest, cross_compile, rustc_host, str}` for project construction and normalized output matching.
- `crate::utils::cross_compile::{can_run_on_host, disabled}` for environment gating.

## Integration Points
The suite exercises Cargo's target resolution pipeline, config parsing from `.cargo/config.toml`, build-script environment injection, linker selection, per-package target support on nightly, doctest invocation through `rustdoc`, and host-config feature flags such as `target-applies-to-host` and `host-config`. It also validates how target-specific dependencies and metadata are exposed to build scripts, which ties directly into Cargo's unit graph and compilation mode selection.

## Risks
Cross-target tests are inherently environment-sensitive: missing targets, inability to execute produced binaries, and platform-specific linker behavior can all cause false negatives. Several assertions depend on exact stderr contracts, so legitimate UX changes in rustc/Cargo output can require synchronized fixture updates. The file also encodes subtle host/target separation rules; regressions there can silently miscompile build scripts or leak target-only dependencies into host builds.

## Test/Build Signals
Strong signals include successful creation of target-specific binaries under `target/<triple>/...`, successful execution of cross-built artifacts when allowed, and exact `rustc`/`rustdoc` command-line fragments showing `--target`, `-C linker=...`, or host-target routing. Negative-path signals include linker-not-found failures, missing dependency errors caused by leaked platform deps, and doctest failures when the wrong linker or target context is applied.
