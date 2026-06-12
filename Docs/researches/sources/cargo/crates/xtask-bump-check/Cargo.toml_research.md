# Research: sources/cargo/crates/xtask-bump-check/Cargo.toml

## Purpose
Defines the internal `xtask-bump-check` utility that checks whether changed workspace crates have had their versions bumped and then runs semver checks.

## Important APIs/Data Structures
The manifest shows that this tool is deeply integrated with Cargo internals through dependencies on `cargo`, `cargo-util`, `cargo-util-terminal`, `clap`, `git2`, `semver`, `futures`, and tracing crates.

## Control Flow
Build-time flow assembles a CLI binary with Cargo-internal APIs, git repository inspection, semver parsing, and subprocess execution support.

## Dependencies
Primary dependencies are `anyhow`, `cargo`, `cargo-util`, `cargo-util-terminal`, `clap`, `futures`, `git2`, `semver`, `tracing-subscriber`, and `tracing`.

## Integration Points
The manifest positions this crate as a first-class workspace tool rather than a general-purpose published binary. Its dependency graph indicates it can inspect workspaces, registries, and git history directly.

## Risks
Because it depends on internal Cargo crates, it is tightly coupled to the workspace source tree and not suitable as a standalone external tool. Any API churn in those internals will hit this binary directly.

## Test/Build Signals
`publish = false` plus the heavy internal dependency set are the main structural signals. Workspace lint inheritance indicates it must meet the same lint bar as production crates.
