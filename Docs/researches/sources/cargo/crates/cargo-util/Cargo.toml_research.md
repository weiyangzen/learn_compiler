# Research: sources/cargo/crates/cargo-util/Cargo.toml
## Purpose
- Declares the crate metadata and dependency footprint for `cargo-util`, Cargo's general-purpose support crate.

## Important APIs/data structures
- Package metadata sets crate version `0.2.30`, workspace-derived edition/license/repository, and MSRV `1.95`.
- Dependencies show the crate spans file/path operations, hashing, process control, directory walking, atomic state, temporary files, and tracing.
- Target-specific dependencies cover macOS backup exclusion (`core-foundation`), Unix low-level filesystem bits (`libc`), and Windows filesystem/console support (`miow`, `windows-sys`).

## Control flow
- The manifest itself has no runtime logic, but the dependency graph signals conditional compilation across OS-specific utility implementations.
- Workspace lints and inherited package metadata keep policy centralized.

## Dependencies
- Coupled to modules like `src/du.rs`, `src/paths.rs`, and other process/hash helpers exported by `src/lib.rs`.

## Integration points
- Defines the build boundary for Cargo's reusable filesystem, process, hashing, and CI-detection helpers.
- The chosen dependencies indicate this crate is an infrastructure layer consumed broadly inside Cargo.

## Risks
- Missing or mis-scoped platform dependencies would surface only on specific operating systems.
- MSRV and workspace inheritance changes propagate widely because this crate underpins many other internal components.

## Test/build signals
- No explicit test metadata here.
- Successful multi-platform builds are the main signal because many modules in this crate compile only under certain targets.
