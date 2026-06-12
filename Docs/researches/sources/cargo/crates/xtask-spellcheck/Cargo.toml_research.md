# Research: sources/cargo/crates/xtask-spellcheck/Cargo.toml

## Purpose
Defines the internal `xtask-spellcheck` binary that manages and runs the `typos` spellchecker in a version-aligned way.

## Important APIs/Data Structures
The manifest's important signals are dependencies on `cargo_metadata`, `clap`, and `semver`, which support workspace discovery and external tool version management.

## Control Flow
Build-time flow compiles a small CLI wrapper around metadata inspection and subprocess invocation.

## Dependencies
Depends on `anyhow`, `cargo_metadata`, `clap`, and `semver`.

## Integration Points
The crate is designed to integrate with the workspace's GitHub Actions workflow by extracting the desired `typos` version from CI configuration.

## Risks
The wrapper is only as robust as the workflow format it parses and the external `cargo install` path it manages. Manifest complexity itself is low.

## Test/Build Signals
`publish = false` and the dependency set indicate an internal tool concerned with reproducible external-tool execution rather than Cargo internals.
