# Research: sources/cargo/src/bin/cargo/commands/add.rs

## Purpose
This file implements `cargo add`, including CLI shape, dependency-spec parsing, feature assignment, manifest section selection, and delegation to the manifest mutation logic in `cargo::ops::cargo_add`.

## Important APIs/data structures
The main APIs are `cli()`, `exec`, `parse_dependencies`, and `parse_section`. Important data structures are `AddOptions`, `DepOp`, `DepTable`, `FeatureValue`, `IndexMap`, and `IndexSet`.

## Control flow
`exec` loads the workspace, resolves the target package, parses dependency operations from CLI flags, and calls `add(&ws, &options)`. On success it reloads the workspace and resolves it again so dependency changes are reflected immediately.

## Dependencies
The implementation depends on `cargo::ops::cargo_add::{add,AddOptions,DepOp}`, workspace resolution via `resolve_ws`, feature parsing via `FeatureValue`, and manifest table editing types from `toml_mut`. It also uses completion helpers and crates.io registry constants for source selection behavior.

## Integration points
This command integrates with workspace package selection, registry configuration, path/git dependency sources, and Rust-version honoring. Its outputs are consumed by Cargo’s normal resolver and manifest rewriting layers rather than doing file edits directly here.

## Risks
Feature parsing is strict: multi-crate feature activation, inferred crate names, `dep:` syntax, and rename interactions can all trigger user-facing errors. The command also has to reconcile CLI source flags, unstable public-dependency behavior, and exact package targeting inside workspaces.

## Test/build signals
The file exposes many clap constraints and validation branches, which are strong compile-time signals for CLI correctness. Successful behavior also depends on re-resolving the workspace after edits, so integration failures tend to show up as resolver/build breakage rather than local parsing errors.
