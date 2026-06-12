# Research: sources/cargo/tests/testsuite/mock-std/library/test/src/lib.rs

## Purpose
This file implements the mock `test` crate by re-exporting the real `test` crate API and adding a simple marker function.

## Important APIs/Data Structures
- `#![feature(staged_api)]`
- `#![feature(test)]`
- `#![unstable(feature = "test", issue = "none")]`
- `extern crate test;`
- `pub use test::*;`
- `pub fn custom_api() {}`

## Control Flow
There is no runtime control flow in this source. The behavior is compile-time: expose the unstable `test` API and add a fixture-local symbol.

## Dependencies
- Depends on the compiler-provided `test` crate.
- Uses unstable attributes and feature gates.

## Integration Points
This crate is the testing-layer component of the mock sysroot and is pulled in by the synthetic `sysroot` crate.

## Risks
It is tightly coupled to unstable compiler support for the `test` crate. Changes in bootstrap or feature-gate behavior may break the fixture.

## Test/Build Signals
Successful compilation with unstable `test` support and access to the re-exported API are the intended signals.
