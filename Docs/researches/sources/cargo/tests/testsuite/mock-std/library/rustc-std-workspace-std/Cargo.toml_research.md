# Research: sources/cargo/tests/testsuite/mock-std/library/rustc-std-workspace-std/Cargo.toml

## Purpose
This manifest defines the mock `rustc-std-workspace-std` shim crate used in the synthetic sysroot workspace.

## Important APIs/Data Structures
- `[package]` identity with version `1.9.0`.
- `[lib] path = "lib.rs"`.
- `[dependencies] std = { path = "../std" }`.

## Control Flow
Cargo resolves the crate through the workspace patch section and builds it as a wrapper around the local mock `std`.

## Dependencies
- Local path dependency on the mock `std` crate.

## Integration Points
This is the highest-level workspace shim among the three `rustc-std-workspace-*` crates and supports tests that expect rustc-style workspace indirection around `std`.

## Risks
Package identity and dependency path are both contract-sensitive. A mismatch would usually surface as patch-resolution failure.

## Test/Build Signals
The expected signal is successful local resolution through `[patch.crates-io]` and successful compilation of the wrapper crate.
