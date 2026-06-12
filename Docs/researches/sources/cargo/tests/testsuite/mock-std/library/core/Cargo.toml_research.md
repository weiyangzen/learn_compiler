# Research: sources/cargo/tests/testsuite/mock-std/library/core/Cargo.toml

## Purpose
This manifest defines the mock `core` crate used by the synthetic sysroot fixture.

## Important APIs/Data Structures
- `[package]` identity for crate `core`, version `0.1.0`, edition `2018`.
- No explicit dependencies or features are declared.

## Control Flow
Cargo loads the manifest as one of the foundational crates in the mock sysroot dependency graph.

## Dependencies
- No explicit crate dependencies; the crate body itself re-exports the real `core`.

## Integration Points
This is the base layer consumed by the workspace shim crates and by registry fixtures that are meant to depend on a core-like package.

## Risks
Because the manifest is so small, changes to expected sysroot metadata or dependencies would need to be added explicitly here.

## Test/Build Signals
The package should resolve and compile cleanly as a foundational `no_std`-style fixture crate.
