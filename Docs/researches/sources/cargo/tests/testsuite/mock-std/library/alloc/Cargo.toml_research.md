# Research: sources/cargo/tests/testsuite/mock-std/library/alloc/Cargo.toml

## Purpose
This manifest defines the mock `alloc` crate used in synthetic sysroot tests.

## Important APIs/Data Structures
- `[package]` identity for crate `alloc`, version `0.1.0`, edition `2018`.
- `[dependencies]` includes `registry-dep-using-core = { version = "*", features = ['mockbuild'] }`.

## Control Flow
Cargo reads the manifest during mock sysroot resolution and brings in a registry dependency that is specifically configured to exercise `core`-level integration via the `mockbuild` feature.

## Dependencies
- Depends on the external test registry package `registry-dep-using-core`.
- Uses edition 2018 and standard package metadata fields.

## Integration Points
This crate stands between the mock `core` layer and higher sysroot crates. The registry dependency is the important integration surface, because it forces Cargo to handle sysroot-like crates interacting with registry crates that themselves rely on `core`.

## Risks
The manifest assumes the registry test fixture exposes a `mockbuild` feature. If that helper package changes, mock-std coverage breaks at resolution time rather than compile time.

## Test/Build Signals
Success is measured by successful dependency resolution and build of the mock `alloc` crate within the larger mock sysroot fixture.
