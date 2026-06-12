# Research: sources/cargo/tests/testsuite/standard_lib.rs

## Purpose
This file tests Cargo’s `-Zbuild-std` support using a mock sysroot instead of rebuilding the real standard library. It covers crate selection, target/host interactions, command support, caching, doctests, build scripts, and feature propagation.

## Important APIs/Data Structures
- `Setup { rustc_wrapper, real_sysroot }`: runtime configuration for the mock sysroot environment.
- `setup()`: publishes mock registry dependencies and builds a `rustc-wrapper` shim.
- `enable_build_std(e, setup)`: injects environment variables and nightly feature flags required for the mock sysroot.
- `BuildStd` trait on `Execs`: convenience methods `build_std`, `build_std_arg`, and `target_host`.

## Control Flow
The file begins by seeding registry crates that call custom mock sysroot APIs, then building a wrapper that selectively rewrites `--sysroot` behavior based on whether rustc is compiling sysroot crates or host units. Each test constructs a minimal package and runs one or more Cargo commands with `-Zbuild-std`, covering full std builds, core-only builds, mixed host/target cases, rebuild freshness, tests/benches/docs/doctests, proc-macro-only crates, absence of implicit `alloc`, incremental disabling, config-driven unstable settings, feature selection, `fetch`, and metadata propagation from std build scripts into user builds.

## Dependencies
- `cargo_test_support::ProjectBuilder`, `Execs`, `project`, `paths`, `rustc_host`, and `cross_compile`.
- `cargo_test_support::registry::{Dependency, Package}` for synthetic registry dependencies.
- Mock std sources under `tests/testsuite/mock-std/library`.

## Integration Points
- Drives Cargo’s std-aware dependency graph construction and per-target unit scheduling.
- Interacts with environment configuration (`RUSTC_WRAPPER`, `RUSTFLAGS`, `RUSTDOCFLAGS`, `REAL_SYSROOT`) and Cargo unstable flags.
- Validates command behavior across `build`, `check`, `run`, `test`, `bench`, `doc`, `fetch`, and doctests.

## Risks
- Broad, infrastructure-heavy coverage means regressions can arise from Cargo graph logic, wrapper env setup, mock sysroot shape, or target installation state.
- Host/target mixing and sysroot substitution are subtle; incorrect `--sysroot` handling can appear only in specific commands or targets.
- Output-order sensitivity is partly mitigated with unordered assertions, but exact command fragments still matter.

## Test/Build Signals
- Success cases assert compile logs, doctest/test output, fetch/download behavior, and freshness markers like `[FRESH] std`.
- Failure coverage includes missing `alloc` in scope and target-specific expectations.
- Several tests verify non-obvious invariants: no duplicate rebuilds, no incremental artifacts for std, and propagation of `DEP_*` metadata to user build scripts.
