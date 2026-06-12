# Research: sources/cargo/crates/home/Cargo.toml

## Purpose
Defines the `home` crate, which provides Cargo/rustup-specific home directory resolution semantics instead of relying on `std::env::home_dir` behavior directly.

## Important APIs/data structures
- Package metadata: `home` version `0.5.13`, docs.rs documentation, curated `include` list, workspace rust-version and lints.

## Control flow
- Manifest only; selects `src/lib.rs` as the default library entrypoint.
- The small `include` list indicates this crate is packaged as a minimal standalone utility.

## Dependencies
- No external dependencies declared; implementation is std-only.

## Integration points
- Shared between Cargo and rustup for consistent interpretation of `HOME`, `CARGO_HOME`, and `RUSTUP_HOME`.
- The absence of external dependencies makes it suitable for foundational bootstrap contexts.

## Risks
- Any semantic change in the library affects multiple tooling projects because the crate advertises canonical path resolution behavior.
- Packaging is intentionally narrow; adding new runtime assets would require manifest updates.

## Test/build signals
- No explicit test or feature sections here.
- Build signal is simplicity: std-only crate with workspace-managed linting and MSRV.
