# Research: sources/cargo/tests/build-std/main.rs

## Purpose
This file is a dedicated high-cost integration suite for Cargo's `-Zbuild-std` flow. Unlike lighter standard-library tests, it exercises real standard-library source builds and validates that Cargo can compile, run, test, and document crates while rebuilding std components under nightly-only settings.

## Important APIs/data structures
- `enable_build_std(e: &mut Execs, arg: Option<&str>, isolated: bool)`: central helper that injects `-Zbuild-std`, `-Zpublic-dependency`, nightly masquerading, and optional environment isolation.
- `trait BuildStd for Execs`: fluent extension methods `build_std`, `build_std_arg`, `build_std_isolated`, and `target_host` used by every test to normalize invocation patterns.
- `Project` and `Execs` from `cargo_test_support`: the core test harness objects used to materialize temporary projects and run Cargo commands with stderr assertions.
- `CargoProjectExt for Project`: local helper that creates `Execs` by resolving the Cargo test binary via `cargo_exe()`.
- `target_spec_json()`, `rustc_host()`, and `paths::sysroot()`: helpers that let tests cover custom JSON targets, host-target selection, and sysroot-derived tool lookup.

## Control flow
The file starts by defining shared `-Zbuild-std` configuration helpers, then runs a sequence of `#[cargo_test(build_std_real)]` integration cases. `basic` is the anchor scenario and checks `check`, `build`, `run`, and `test`, including assertions that rebuilt std artifacts leave `.rlib` outputs but no `.dylib` outputs in `target/<host>/debug/deps`. Later tests cover narrower regressions: `lto` checks thin-LTO with system linker behavior; `host_proc_macro` ensures proc-macro support when std and `proc_macro` are rebuilt; `cross_custom` and `custom_test_framework` validate custom target JSON handling; `remap_path_scope` validates backtrace/path remapping on Linux; `test_proc_macro` checks unit testing for proc-macro crates; and the final tests verify warning suppression and feature preservation when extra `build-std-features` are passed.

## Dependencies
- Internal test harness imports from `cargo_test_support`, especially `Project`, `Execs`, `project()`, `basic_manifest`, `paths`, `rustc_host`, `target_spec_json`, and `str!`.
- `snapbox::cmd::cargo_bin!` for locating the Cargo binary under test.
- Standard library modules `std::env` and `std::path::{Path, PathBuf}` for PATH rewriting and path assertions.
- Implicit nightly-only Cargo feature gates: `build-std`, `public-dependency`, `json_target_spec`, `trim-paths`, and `build_std_real` test gating.

## Integration points
- Exercises Cargo's std-aware planning, artifact layout, doctest/test execution, and proc-macro host/target separation.
- Touches target resolution for host triples and custom JSON targets.
- Relies on `cargo_test_support`'s isolated project builder and process assertion machinery rather than production Cargo entrypoints directly.
- Uses PATH/sysroot manipulation to ensure external linker tooling and rust-lld lookup behave correctly in custom-target test mode.

## Risks
- The suite is intentionally expensive and network/cache sensitive; comments explicitly warn against adding routine tests here.
- Non-isolated runs reuse user-like Cargo home state to reduce repeated downloads, which can introduce `[BLOCKING]` lock-contention noise and environment sensitivity.
- Several assertions are platform-specific or conditional, especially Linux-only path remapping and x86_64-unknown-linux-gnu linker behavior.
- The local `CargoProjectExt::cargo` helper bypasses some default harness wrappers, so future changes to Cargo binary discovery or command setup could break multiple tests at once.

## Test/build signals
- Positive signals are exact stderr patterns such as `[FINISHED]`, `[RUNNING]`, `[DOCTEST]`, and absence of redundant `[UPDATING]` during repeat builds.
- `basic` additionally inspects filesystem outputs to confirm `.rlib` presence and `.dylib` absence under rebuilt std dependencies.
- `remap_path_scope` uses a failing run with `RUST_BACKTRACE=1` and pattern-matched panic frames as its success criterion.
- The entire file only runs under `#[cargo_test(build_std_real)]`, signaling that CI or explicit environment gating is required before these tests execute.
