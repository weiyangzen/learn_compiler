# Research: sources/cargo/tests/testsuite/mock-std/library/rustc-std-workspace-core/lib.rs

## Purpose
This source file implements the mock `rustc-std-workspace-core` shim as a `no_std` re-export of the mock `core` crate.

## Important APIs/Data Structures
- `#![no_std]`
- `pub use core::*;`

## Control Flow
There is no runtime logic; the entire behavior is API forwarding.

## Dependencies
- Depends on the local mock `core` crate.

## Integration Points
It completes the `rustc-std-workspace-core` patch story started by the workspace manifest and is consumed by resolution/build flows that expect this shim crate to exist.

## Risks
The file only validates naming and wiring, not semantic behavior. More detailed coverage must come from consumers of the re-exported API.

## Test/Build Signals
Successful `no_std` compilation and symbol forwarding are the intended signals.
