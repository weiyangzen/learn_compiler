# Research: sources/cargo/tests/testsuite/mock-std/library/panic_unwind/Cargo.toml

## Purpose
This manifest defines the mock `panic_unwind` runtime crate used by the synthetic sysroot fixture.

## Important APIs/Data Structures
- `[package]` identity for `panic_unwind`, version `0.1.0`, edition `2018`.
- No explicit dependencies listed in the manifest.

## Control Flow
Cargo loads this package when the mock `test` crate depends on a panic runtime crate.

## Dependencies
- Manifest-level dependencies are absent; the code relies on compiler/runtime semantics.

## Integration Points
This crate fills the panic-runtime slot in the mock sysroot layering, allowing tests to model a more realistic standard-library graph.

## Risks
The crate shape depends on language features and crate attributes in the source file. If panic runtime expectations change, the manifest alone will not surface the issue clearly.

## Test/Build Signals
The signal is that Cargo can resolve and compile the crate where a panic runtime is expected.
