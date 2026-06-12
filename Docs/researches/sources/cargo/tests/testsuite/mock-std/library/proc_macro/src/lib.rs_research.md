# Research: sources/cargo/tests/testsuite/mock-std/library/proc_macro/src/lib.rs

## Purpose
This file implements a mock `proc_macro` crate by re-exporting the real `proc_macro` API and adding a fixture-specific function.

## Important APIs/Data Structures
- `#![feature(staged_api)]` and `#![stable(...)]`.
- `extern crate proc_macro;`
- `pub use proc_macro::*;`
- `pub fn custom_api() {}`.

## Control Flow
There is no runtime control flow. The source is compile-time scaffolding that mirrors libstd-style metadata and re-exports.

## Dependencies
- Depends on the compiler-provided `proc_macro` crate.
- Uses staged API attributes for standard-library-like structure.

## Integration Points
This is one of the mock sysroot crates pulled in by `sysroot`, allowing tests to verify that Cargo can resolve a proc-macro-flavored sysroot component alongside `std` and `test`.

## Risks
Because proc-macro support is compiler-sensitive, any change in the environment's availability of `proc_macro` could invalidate the fixture quickly.

## Test/Build Signals
Successful compilation and availability of the re-exported API are the relevant signals.
