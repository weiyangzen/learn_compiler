# Research: sources/cargo/crates/xtask-build-man/Cargo.toml

## Purpose
Defines the internal `xtask-build-man` binary for generating man pages inside the Cargo workspace.

## Important APIs/Data Structures
The key manifest facts are that it is unpublished, inherits workspace edition/lints, and has no direct library dependencies. That implies the source relies primarily on the standard library and workspace-provided environment variables.

## Control Flow
At build time this crate compiles into a small utility binary with no extra dependency graph beyond the standard library.

## Dependencies
No explicit dependencies beyond workspace settings.

## Integration Points
The manifest places the man-page builder alongside other xtask utilities without exposing it as a public crate.

## Risks
Because the manifest is so thin, compatibility risks are almost entirely in the source logic and the external `cargo run --package mdman` invocation it performs.

## Test/Build Signals
`publish = false` and empty `[dependencies]` signal a lightweight internal tool.
