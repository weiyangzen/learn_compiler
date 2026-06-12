# Research: sources/cargo/tests/testsuite/mock-std/library/proc_macro/Cargo.toml

## Purpose
This manifest defines the mock `proc_macro` crate in the synthetic sysroot fixture.

## Important APIs/Data Structures
- `[package]` identity for crate `proc_macro`, version `0.1.0`, edition `2018`.
- No explicit dependencies in the manifest.

## Control Flow
Cargo reads the manifest when resolving the mock sysroot graph, particularly through the `sysroot` crate's dependency on `proc_macro`.

## Dependencies
- No manifest-level dependencies; code-level dependency is on the real `proc_macro` crate.

## Integration Points
This crate lets the mock sysroot expose a proc-macro-like component without recreating proc-macro functionality from scratch.

## Risks
As with the other mock sysroot crates, the manifest is intentionally skeletal and may need augmentation if tests start asserting more package metadata.

## Test/Build Signals
The main signal is successful resolution and build within the synthetic sysroot workspace.
