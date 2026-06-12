# Research: sources/cargo/crates/cargo-test-macro/Cargo.toml

## Purpose
Defines the proc-macro crate that supplies Cargo’s custom `#[cargo_test]` test attribute.

## Important APIs/Data Structures
- Package metadata identifies the crate as a helper macro for Cargo’s testsuite.
- `[lib] proc-macro = true` is the key build setting that changes compilation mode from a normal library to a procedural macro crate.

## Control Flow
- Cargo uses this manifest to compile the crate as a procedural macro plugin.
- Workspace inheritance supplies shared edition, repository, and lint policy while the crate pins its own `rust-version`.

## Dependencies
- No explicit crate dependencies are listed here; the macro source relies on the standard `proc_macro` interface and stdlib only.
- Workspace lint configuration applies across the crate.

## Integration Points
- The produced macro is re-exported and consumed by [sources/cargo/crates/cargo-test-support/src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/lib.rs).
- The fixed MSRV note matters because proc-macro compilation must succeed on the workspace toolchain floor.

## Risks
- Proc-macro crates are compiled in a distinct mode, so manifest misconfiguration would fail the whole Cargo test harness setup quickly.
- Since there are no explicit dependencies, any future need for parsing helpers would require manifest expansion.

## Test/Build Signals
- Successful compilation of downstream `cargo-test-support` and its tests implicitly validates this manifest’s proc-macro configuration.
