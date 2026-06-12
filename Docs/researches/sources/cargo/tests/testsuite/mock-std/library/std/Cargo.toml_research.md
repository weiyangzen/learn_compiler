# Research: sources/cargo/tests/testsuite/mock-std/library/std/Cargo.toml

## Purpose
This manifest defines the mock `std` crate in the synthetic sysroot fixture, including both registry and local path dependencies plus a feature toggle used by downstream crates.

## Important APIs/Data Structures
- `[package]` identity for crate `std`, version `0.1.0`, edition `2018`.
- `[dependencies]`
  `registry-dep-using-alloc = { version = "*", features = ['mockbuild'] }`
  `dep_test = { path = "../../dep_test" }`
- `[features] feature1 = []`

## Control Flow
Cargo resolves registry and path dependencies for the mock `std` crate and makes `feature1` available for propagation from the `sysroot` crate.

## Dependencies
- Registry helper crate `registry-dep-using-alloc`.
- Local path crate `dep_test`.

## Integration Points
This crate is central to the mock sysroot graph. It connects local workspace fixtures, registry fixtures, and feature propagation into the higher `sysroot` and `test` crates.

## Risks
The manifest assumes the test registry provides the expected helper crate and feature. Any mismatch can break sysroot fixture resolution. Feature propagation from `sysroot` also depends on the exact `feature1` spelling.

## Test/Build Signals
Signals come from successful resolution of mixed registry/path dependencies and correct downstream feature activation through `sysroot`.
