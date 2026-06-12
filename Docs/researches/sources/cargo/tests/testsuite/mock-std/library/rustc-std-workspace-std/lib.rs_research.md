# Research: sources/cargo/tests/testsuite/mock-std/library/rustc-std-workspace-std/lib.rs

## Purpose
This file implements the mock `rustc-std-workspace-std` shim as a direct re-export of the mock `std` crate.

## Important APIs/Data Structures
- `pub use std::*;`
- Unlike the `core` and `alloc` shims, it does not declare `#![no_std]`.

## Control Flow
There is no runtime control flow. The crate's only job is to forward the `std` API surface.

## Dependencies
- Depends on the mock `std` crate.

## Integration Points
It closes the local patch loop for crates that reference `rustc-std-workspace-std` from the registry.

## Risks
This file is intentionally minimal and therefore only tests wiring. If the mock `std` crate changes shape, this wrapper automatically inherits that behavior.

## Test/Build Signals
Compilation and correct re-export visibility are the relevant signals.
