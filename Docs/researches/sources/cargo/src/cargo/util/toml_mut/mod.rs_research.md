# Research: sources/cargo/src/cargo/util/toml_mut/mod.rs

## Purpose
This module is the namespace root for Cargo's mutable-manifest utilities. It separates low-level TOML editing from the richer immutable manifest loader in `crate::core::manifest::Manifest` and exposes the focused submodules used for dependency and manifest mutation.

## Important APIs/Data Structures
- `pub mod dependency`: editable dependency parsing and serialization.
- `pub mod manifest`: editable manifest/document/file abstractions.
- `pub mod upgrade`: semver requirement bumping for dependency edits.

## Control Flow
There is no runtime logic in this file. Its role is organizational: callers import `crate::util::toml_mut::*` and are routed to the dependency editor, local manifest editor, or requirement-upgrade helper depending on the editing task.

## Dependencies
- Depends only on the three sibling submodules it re-exports.
- The doc comment explicitly contrasts this namespace with `crate::core::manifest::Manifest`, clarifying architectural boundaries inside Cargo.

## Integration Points
- Provides the public surface for in-place manifest editing code paths.
- Establishes `LocalManifest` in `manifest` as the expected editing entrypoint for most callers.
- Groups together the components used by commands that add, remove, or upgrade dependencies without reparsing the entire manifest into Cargo core types.

## Risks
- The file itself is low risk, but it defines the public shape of the mutable-manifest subsystem. Renaming or moving exports here would ripple into all editing call sites.
- The documentation creates an explicit contract that these utilities stay TOML-document-oriented rather than adopting the heavier normalization behavior of the immutable manifest loader.

## Test/Build Signals
- There are no tests or executable statements here; build health is mainly whether downstream modules compile and public imports remain stable.
- The doc comments are the main maintenance signal: they identify intended entrypoints and subsystem boundaries for Cargo developers.
