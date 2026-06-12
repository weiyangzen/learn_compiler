# Research: sources/cargo/tests/testsuite/mock-std/library/std/src/lib.rs

## Purpose
This file defines the mock `std` crate by re-exporting the real standard library, adding a marker API, and exposing a feature-gated function for feature-propagation tests.

## Important APIs/Data Structures
- `#![feature(staged_api)]` and `#![stable(...)]`.
- `pub use std::*;`
- `pub fn custom_api() {}`
- `#[cfg(feature = "feature1")] pub fn conditional_function() {}`

## Control Flow
There is no runtime control flow. Compile-time feature gating controls whether `conditional_function` exists, which is the important behavior for dependent tests.

## Dependencies
- Depends on the real `std` crate.
- Depends on the manifest feature `feature1`.

## Integration Points
This is the main standard-library-shaped crate in the mock sysroot. `sysroot` re-exports or depends on it, and tests can observe both unconditional and feature-conditional API exposure.

## Risks
Feature-gated API coverage is intentionally narrow; if tests need richer conditional behavior, this file would need more structure. The staged API annotations also keep it coupled to compiler support.

## Test/Build Signals
Successful compilation and correct presence or absence of `conditional_function` under `feature1` are the key signals.
