# Research: sources/cargo/crates/build-rs-test-lib/build.rs

## Purpose
This build script is an end-to-end smoke test for the `build-rs` crate. It calls nearly every input accessor and a few output emitters to prove the typed wrapper matches Cargo's build-script protocol.

## Important APIs/Data Structures
- `smoke_test_inputs()` uses many functions from `build_rs::input`, including Cargo env readers, cfg readers, target/toolchain readers, and package metadata readers.
- `main` emits `rerun_if_changed("build.rs")`, `rustc_check_cfgs(&["did_run_build_script"])`, and `rustc_cfg("did_run_build_script")`.
- Unstable accessors are gated behind the crate feature `unstable`.

## Control Flow
- `main` first evaluates `smoke_test_inputs`, causing each accessor to read and debug-print its value.
- It then emits build-script directives that constrain reruns and define a custom cfg checked by the crate's test.
- Any missing or malformed expected environment variable causes the accessor layer to panic, failing the build.

## Dependencies
- Depends on Cargo running the script with the standard build-script environment populated.
- Depends on the local `build-rs` crate's `input` and `output` modules.
- Uses `dbg!`, so stdout/stderr behavior is part of the smoke-test footprint.

## Integration Points
- Pairs with `src/lib.rs`, whose test asserts the emitted cfg exists at compile time.
- Exercises both stable and optional unstable APIs from the helper crate.

## Risks
- This is intentionally broad and panic-heavy, so any protocol mismatch surfaces as a build failure.
- Debug printing is acceptable for a test crate but would be noisy in production build scripts.

## Test/Build Signals
- Successful build proves the typed readers can observe the active Cargo environment.
- Successful test compilation and execution prove emitted cfg directives propagate correctly.
