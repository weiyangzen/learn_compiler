# Research: sources/cargo/src/bin/cargo/commands/install.rs

## Purpose
This file implements `cargo install`, covering registry/git/path/current-directory sources, crate/version parsing, install-root selection, listing installed binaries, and compile-option setup for installation builds.

## Important APIs/data structures
The central APIs are `cli()`, `exec`, `parse_crate`, `parse_semver_flag`, and `resolve_crate`. Important structures include `CrateVersion`, `SourceId`, `Workspace`, `VersionReq`, and shared compile options.

## Control flow
`exec` first adjusts `GlobalContext` rooting based on the selected source, normalizes local paths, parses and validates crate/version arguments, resolves the source (`git`, `path`, current directory, chosen registry/index, or crates.io), builds compile options with a default release profile, and then either lists installed packages or calls `ops::install`.

## Dependencies
This file depends on `cargo::ops`, `cargo::core::{SourceId,GitReference,Workspace}`, `semver`, path normalization utilities, URL parsing helpers, and package-name validation from `cargo_util_schemas`. It also uses shared compile-option helpers and target/feature/profile parsing.

## Integration points
It is heavily integrated with source selection, install tracking, rust-version policy, workspace context for local installs, and the installation backend. It also contains user-facing guidance for common mistakes like missing `@`, mistaken `+toolchain`, or using an HTTP URL instead of `--git`.

## Risks
This file has many validation branches and source combinations, so precedence bugs are a real risk. Context re-rooting, path normalization, and current-directory installs are particularly sensitive because they affect how Cargo discovers config and manifests before the actual install operation.

## Test/build signals
There are no inline tests here, but the file has strong typed parsing and explicit error shaping. Correct build behavior depends on choosing the right source, effective profile, and compile options before entering `ops::install`.
