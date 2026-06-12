# Research: sources/cargo/tests/testsuite/mock-std/library/rustc-std-workspace-core/Cargo.toml

## Purpose
This manifest defines the mock `rustc-std-workspace-core` shim crate for the synthetic sysroot fixture.

## Important APIs/Data Structures
- `[package]` identity with version `1.9.0`.
- `[lib] path = "lib.rs"`.
- `[dependencies] core = { path = "../core" }`.

## Control Flow
Cargo resolves this crate through the workspace patch table and builds it as a wrapper around the local mock `core`.

## Dependencies
- Local path dependency on the mock `core` crate.

## Integration Points
This is the `core`-level rustc workspace shim used to keep sysroot-like dependency names local to the test fixture.

## Risks
As with the other shim manifests, changing package identity can break the patch contract with the workspace root.

## Test/Build Signals
Successful patched resolution and compilation indicate the shim is behaving as intended.
