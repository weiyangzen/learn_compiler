# Research: sources/cargo/src/bin/cargo/commands/uninstall.rs

## Purpose
This file implements `cargo uninstall`, including uninstall target parsing and shell completions backed by Cargo’s install tracking database.

## Important APIs/data structures
The important APIs are `cli()`, `exec`, `get_installed_crates`, `get_installed_package_candidates`, and `get_installed_packages`. `PackageId` and `BTreeSet<String>` are the main data types used for completion data.

## Control flow
`exec` resolves the install root, validates that `--package` is not present without a value, derives uninstall specs from positional or package inputs, and calls `ops::uninstall`. The helper functions create a temporary completion `GlobalContext`, load the install tracker, and expose installed binaries or package names for clap completion.

## Dependencies
It depends on `cargo::ops`, `InstallTracker`, package-ID types, completion helpers, and shared command-prelude parsing. The completion path also relies on `ops::resolve_root`.

## Integration points
This command integrates with Cargo’s installation tracking state instead of workspaces or manifests. Its completion helpers are notable because they introspect installed packages directly, improving CLI discoverability.

## Risks
The main local risk is ambiguity between positional specs and `--package`, plus stale or missing install-tracker state during completion. Since completions instantiate their own context, environment/config mismatches could produce incomplete suggestions.

## Test/build signals
There are no inline tests. The strongest local signals are the explicit error for valueless `--package` and the fact that completion helpers gracefully fall back to empty lists on failure.
