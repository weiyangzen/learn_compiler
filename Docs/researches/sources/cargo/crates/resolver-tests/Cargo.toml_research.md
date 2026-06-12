# Research: sources/cargo/crates/resolver-tests/Cargo.toml

## Purpose
Defines the internal `resolver-tests` crate, which packages Cargo resolver test helpers, a SAT-based validator, and extensive integration/property tests.

## Important APIs/data structures
- Package metadata: unpublished crate `resolver-tests`.
- Dependencies: `cargo`, `cargo-platform`, `cargo-util-schemas`, `cargo-util`, `proptest`, `varisat`.
- Dev dependency: `snapbox`.

## Control flow
- Manifest only; compiles a support library plus test targets under `tests/`.
- Dependency set reflects three roles:
  - direct use of Cargo resolver internals,
  - randomized/proptest generation,
  - SAT-model cross-checking.

## Dependencies
- Workspace-managed edition and lints.

## Integration points
- This crate exists to test the Cargo resolver from inside the workspace with direct access to internal types.
- `varisat` is a notable integration choice because the test harness validates Cargo's decisions against a separate constraint solver model.

## Risks
- Tight coupling to Cargo internals means upstream resolver API changes can break this crate frequently.
- Property-test runtime can become expensive if generator or shrink behavior changes.

## Test/build signals
- The crate itself is test infrastructure; its build signal is the ability to compile against current Cargo internals and run the integration suite.
