# Research: sources/cargo/src/bin/cargo/commands/remove.rs

## Purpose
This file implements `cargo remove`, including dependency removal, workspace/package disambiguation, manifest-section selection, and follow-up garbage collection of unused workspace metadata and patches.

## Important APIs/data structures
The important APIs are `cli()`, `exec`, `parse_section`, `gc_workspace`, `spec_has_match`, and `gc_unused_patches`. Core structures include `RemoveOptions`, `DepTable`, `Workspace`, `LocalManifest`, `Dependency`, `PackageIdSpec`, and `Resolve`.

## Control flow
`exec` resolves the workspace and target package, gathers dependency names, builds `RemoveOptions`, and calls `cargo_remove::remove`. If not in dry-run mode it then cleans workspace-level dependency/profile/replace sections, reloads and re-resolves the workspace, and optionally removes unused patch entries before a final resolve.

## Dependencies
The file depends on `cargo::ops::cargo_remove`, workspace resolution via `resolve_ws`, TOML mutation helpers, dependency/source interpretation, and semver/package-spec logic for cleanup. It also uses workspace package listing helpers for better ambiguity handling.

## Integration points
This command is more than a simple wrapper: it integrates manifest mutation with workspace-wide hygiene. It edits root workspace dependency tables, profile package overrides, replace sections, and patch sections based on the post-removal dependency graph.

## Risks
The cleanup logic is the highest-risk part because it mutates multiple manifest sections after the initial removal. Mistakes in `spec_has_match` or patch cleanup could delete still-needed workspace metadata, especially in complicated manifests using workspace deps, patches, or version-specific profile overrides.

## Test/build signals
There are no local tests, so confidence relies on typed manifest editing and repeated resolver passes after mutation. The presence of dry-run support and explicit workspace reload/re-resolve steps suggests the file expects integration-level validation rather than isolated unit checks.
