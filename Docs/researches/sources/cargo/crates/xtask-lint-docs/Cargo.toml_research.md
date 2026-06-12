# Research: sources/cargo/crates/xtask-lint-docs/Cargo.toml

## Purpose
Defines the internal `xtask-lint-docs` utility that regenerates or verifies Cargo lint documentation.

## Important APIs/Data Structures
The manifest highlights dependencies on `cargo`, `clap`, `itertools`, and `anyhow`, which matches a documentation generator that inspects Cargo's built-in lint metadata.

## Control Flow
Build-time flow is straightforward: compile a non-published binary with access to Cargo's lint tables.

## Dependencies
Depends on `anyhow`, `cargo`, `clap`, and `itertools`.

## Integration Points
By depending on the main `cargo` crate, this tool can read authoritative lint definitions directly instead of duplicating them in documentation.

## Risks
As with other internal xtasks, the binary is tightly coupled to Cargo internals. Any lint metadata API changes will require coordinated source updates.

## Test/Build Signals
`publish = false` and workspace lints show internal-tool status. Dependency selection signals that the source will read lint tables and format deterministic output.
