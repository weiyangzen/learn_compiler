# Research: sources/cargo/tests/testsuite/mock-std/library/Cargo.toml

## Purpose
This workspace manifest defines the root of the mock standard-library fixture used by Cargo tests. It selects the minimal members that represent the synthetic sysroot entry points and wires local patches for `rustc-std-workspace-*` crates.

## Important APIs/Data Structures
- `[workspace]` with `resolver = "1"` and members `std` and `sysroot`.
- `[patch.crates-io]` overrides for `rustc-std-workspace-core`, `rustc-std-workspace-alloc`, and `rustc-std-workspace-std`.

## Control Flow
Cargo loads this manifest as a workspace root, discovers `std` and `sysroot`, and applies the patch section whenever crates.io resolution would otherwise request the workspace shim crates.

## Dependencies
- Depends on Cargo workspace semantics and patch resolution.
- The actual patched crates live in sibling directories under `mock-std/library`.

## Integration Points
This is the top-level entry point for the entire mock-std fixture. It coordinates the synthetic sysroot packages and ensures registry references to rustc workspace shims stay local to the test tree.

## Risks
Using `resolver = "1"` is intentional and can matter for compatibility-sensitive tests; changing it could alter feature resolution. The workspace members are deliberately sparse, so adding new crates without updating this manifest may leave them disconnected from fixture builds.

## Test/Build Signals
The workspace succeeds when Cargo can resolve the mock sysroot graph with the patches applied and without contacting crates.io for the shim crates.
