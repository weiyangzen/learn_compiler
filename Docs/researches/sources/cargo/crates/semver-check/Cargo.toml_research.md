# Research: sources/cargo/crates/semver-check/Cargo.toml

## Purpose
Defines a non-published helper binary crate used to validate examples in Cargo's semver compatibility documentation chapter.

## Important APIs/Data Structures
The manifest declares only one dependency, `tempfile`, which matches the source's temporary-file-based compilation workflow. `publish = false` is the key package-level constraint.

## Control Flow
Build-time flow is simple: compile a workspace binary using inherited edition settings and the `tempfile` crate. There are no feature flags or platform-specific dependencies.

## Dependencies
Depends on `tempfile` and workspace edition/lint configuration.

## Integration Points
This manifest wires the `semver-check` runner into the Cargo workspace as an internal tool rather than a distributable crate.

## Risks
Its minimal dependency set means most breakage will come from the source logic or toolchain assumptions, not manifest complexity. As a non-published tool, versioning discipline matters less than workspace compatibility.

## Test/Build Signals
`publish = false` and workspace lint inheritance indicate internal-tool status. The lone dependency is a strong clue that tests are filesystem-sandboxed rather than networked.
