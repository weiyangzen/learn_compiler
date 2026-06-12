# Research: sources/cargo/tests/testsuite/utils/mod.rs

## Purpose
This module is the lightweight root for testsuite utilities. It exposes shared helper submodules and provides a top-level helper for creating raw Cargo process builders outside a specific `Project`.

## Important APIs/Data Structures
- Public submodules:
  - `cross_compile`
  - `ext`
  - `tools`
- `cargo_process(arg_line: &str) -> Execs`:
  - creates a generic Cargo command builder.
- `cargo_exe() -> PathBuf`:
  - resolves the path to the tested Cargo binary with `snapbox::cmd::cargo_bin!("cargo")`.
- Imported support types:
  - `Execs`
  - `process(...)`
  - `execs()`
  - `ArgLineCommandExt`

## Control Flow
`cargo_process(...)` performs a small amount of setup:
1. Resolve the Cargo binary path.
2. Create a process builder with `process(&cargo)`.
3. Export `CARGO=<path>` into the child environment.
4. Parse and append the provided argument line.
5. Wrap the process builder into an `Execs` assertion object via `execs().with_process_builder(p)`.

`cargo_exe()` is a simple shared resolver with no branching logic.

## Dependencies
- `std::path::PathBuf`
- `cargo_test_support::{ArgLineCommandExt, Execs, execs, process}`
- `snapbox::cmd`

## Integration Points
- Serves as the namespace root for the testsuite utility layer.
- Enables tests that need a Cargo command not tied to a fixture `Project`.
- Re-exports the specialized helper modules used elsewhere in the testsuite.

## Risks
- Minimal code surface, but it is shared infrastructure: incorrect `CARGO` env wiring or cargo-binary resolution would break many tests.
- Duplication with `ext.rs` means there are two similar cargo-binary helpers; if one changes and the other does not, behavior can diverge subtly.

## Test/Build Signals
- Indirectly validated by any tests using generic Cargo process helpers.
- The main signal is consistency of command construction and argument parsing across the testsuite utility layer.
