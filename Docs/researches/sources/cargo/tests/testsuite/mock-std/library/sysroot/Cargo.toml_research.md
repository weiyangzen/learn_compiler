# Research: sources/cargo/tests/testsuite/mock-std/library/sysroot/Cargo.toml

## Purpose
This manifest defines the synthetic `sysroot` crate that ties together the mock standard-library components.

## Important APIs/Data Structures
- `[package]` identity for crate `sysroot`, version `0.1.0`, edition `2018`.
- `[dependencies]` on `proc_macro`, `std`, and `test` via local paths.
- `[features]`
  `panic-unwind = []`
  `backtrace = []`
  `feature1 = ["std/feature1"]`
  `default = []`

## Control Flow
Cargo resolves this crate as the high-level sysroot entry point and forwards `feature1` into the `std` crate when enabled.

## Dependencies
- Local path dependencies on the other major mock sysroot crates.

## Integration Points
This is the crate that models a top-level sysroot package from Cargo's perspective. It aggregates `proc_macro`, `std`, and `test`, and provides feature plumbing used in fixture-based tests.

## Risks
Feature forwarding is the key behavior. If the `feature1` mapping drifts from the `std` crate, tests may silently stop exercising the intended path.

## Test/Build Signals
The signal is successful aggregate resolution and correct feature propagation through the sysroot wrapper.
