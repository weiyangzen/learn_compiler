# Research: sources/cargo/tests/testsuite/mock-std/library/core/src/lib.rs

## Purpose
This file defines the mock `core` crate by re-exporting the real `core` API and adding a marker function, giving Cargo tests a sysroot-like crate with stable annotations.

## Important APIs/Data Structures
- `#![no_std]`, `#![feature(staged_api)]`, `#![stable(...)]`.
- `pub use core::*;`: re-exports the actual `core` prelude and modules.
- `pub fn custom_api() {}`: fixture-specific marker symbol.

## Control Flow
The file has no runtime control flow. Its effect is compile-time: apply libcore-style attributes, re-export the upstream crate, and expose a small custom function.

## Dependencies
- Depends on the real compiler-provided `core` crate.
- Uses staged API attributes to mirror standard-library internals.

## Integration Points
This crate is the lowest Rust-level layer in the mock sysroot and feeds the workspace shim crates as well as registry fixtures expecting a core-like dependency.

## Risks
The self-reexport pattern and stability annotations depend on compiler behavior that can be sensitive in bootstrap/sysroot scenarios. Any change in how Cargo or rustc treat synthetic sysroot crates may surface here first.

## Test/Build Signals
Successful build as a `no_std` crate and visibility of the re-exported `core` API are the intended signals.
