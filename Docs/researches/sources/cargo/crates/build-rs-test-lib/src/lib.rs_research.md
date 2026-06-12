# Research: sources/cargo/crates/build-rs-test-lib/src/lib.rs

## Purpose
This file provides the minimal runtime assertion for the `build-rs` smoke-test crate. It checks that the build script's emitted cfg is visible to compiled Rust code.

## Important APIs/Data Structures
- Single `#[test] fn test()` using `const { assert!(cfg!(did_run_build_script)) };`.
- The cfg name `did_run_build_script` is emitted by the adjacent `build.rs`.

## Control Flow
- During compilation, `cfg!(did_run_build_script)` is evaluated in a const context.
- If the build script failed to emit the cfg, compilation of the test fails before runtime.

## Dependencies
- Depends on `build.rs` running successfully and using `build_rs::output::rustc_cfg`.

## Integration Points
- Closes the loop for the `build-rs` integration smoke test by validating build-script output from inside crate code.

## Risks
- Extremely narrow coverage: it validates one emitted cfg but not the semantics of every input accessor called in the build script.

## Test/Build Signals
- Passing compilation and test execution show the build script ran and the cfg reached rustc as expected.
