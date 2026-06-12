# Research: sources/cargo/tests/testsuite/mock-std/library/alloc/src/lib.rs

## Purpose
This file defines a thin wrapper crate around the real `alloc` crate for mock sysroot testing, exposing the upstream API plus one custom stable symbol.

## Important APIs/Data Structures
- `#![feature(staged_api)]` and `#![stable(...)]`: mimic standard-library stability annotations.
- `extern crate alloc;` imports the real upstream crate.
- `pub use alloc::*;` re-exports the full `alloc` API surface.
- `pub fn custom_api() {}` adds a fixture-specific symbol.

## Control Flow
There is no dynamic control flow. Compilation behavior is dominated by crate attributes and re-exporting the upstream crate. The custom function exists as a simple marker API.

## Dependencies
- Depends on the built-in `alloc` crate being available to re-export.
- Uses unstable/stability attributes that mirror libstd-style crates.

## Integration Points
This crate is part of the mock sysroot layering and gives tests a crate that looks standard-library-like from Cargo's perspective. The `custom_api` hook can be used by tests to distinguish the fixture crate from the real standard library.

## Risks
Because it re-exports everything from `alloc`, changes in compiler support for staged API attributes or sysroot handling could break the fixture. The circular-looking `extern crate alloc` pattern is intentional but easy to misread.

## Test/Build Signals
The build signal is successful compilation as a mock sysroot crate. Tests also implicitly rely on the crate exposing both the upstream `alloc` API and the custom marker API.
