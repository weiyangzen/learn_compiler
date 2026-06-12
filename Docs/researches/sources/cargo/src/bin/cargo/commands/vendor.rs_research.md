# Research: sources/cargo/src/bin/cargo/commands/vendor.rs

## Purpose
This file implements `cargo vendor`, vendoring dependencies into a local directory while optionally syncing additional manifests and selectively respecting source configuration.

## Important APIs/data structures
Important APIs are `cli()`, `unsupported`, and `exec`. The key structure is `ops::VendorOptions`, which captures destination path, deletion policy, extra manifests, source-config behavior, and versioned-directory mode.

## Control flow
`exec` optionally strips the `source` config from `GlobalContext` so vendoring talks directly to upstream sources, loads the workspace, chooses the destination path, builds `VendorOptions`, and calls `ops::vendor`. The `unsupported` helper defines hidden flags that intentionally produce suggestion-driven errors for features not stabilized in Cargo’s builtin vendor command.

## Dependencies
It depends on `cargo::ops`, mutable config access through `gctx.values_mut()`, `PathBuf`, and clap’s unknown-argument suggestion machinery.

## Integration points
The command integrates with Cargo’s source configuration and vendoring backend. The explicit removal of `source` config unless `--respect-source-config` is set is a critical integration choice because it changes how dependencies are fetched for vendoring.

## Risks
Mutating loaded config state is the most notable risk because it intentionally diverges from normal Cargo source resolution. The unsupported-flag shims also need to stay accurate so users of older `cargo-vendor` features receive actionable migration guidance.

## Test/build signals
No inline tests are present. The main local signals are the explicit config-state mutation, typed path handling, and structured unsupported-flag suggestions.
