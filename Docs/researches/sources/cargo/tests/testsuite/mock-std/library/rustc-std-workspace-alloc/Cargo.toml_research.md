# Research: sources/cargo/tests/testsuite/mock-std/library/rustc-std-workspace-alloc/Cargo.toml

## Purpose
This manifest defines the mock `rustc-std-workspace-alloc` shim crate used to emulate the real rustc workspace indirection in sysroot builds.

## Important APIs/Data Structures
- `[package]` identity with version `1.9.0`.
- `[lib] path = "lib.rs"` to use a flat crate file.
- `[dependencies] alloc = { path = "../alloc" }`.

## Control Flow
Cargo resolves this package through the top-level `[patch.crates-io]` section and then builds it as a simple wrapper around the local mock `alloc` crate.

## Dependencies
- Local path dependency on `../alloc`.

## Integration Points
This crate is one of the patched workspace shims that translate crates.io requests for rustc workspace crates into local fixture crates.

## Risks
The crate version and name are part of the compatibility simulation. Changing them may cause tests expecting rustc-style workspace shims to stop matching.

## Test/Build Signals
The signal is successful patched resolution and re-export wrapper compilation.
