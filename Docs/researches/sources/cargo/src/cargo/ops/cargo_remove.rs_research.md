# Research: sources/cargo/src/cargo/ops/cargo_remove.rs

## Purpose
Implements the core manifest-editing logic behind `cargo remove`, removing dependency entries from a selected dependency table in `Cargo.toml`.

## Important APIs/Data Structures
- `RemoveOptions` carries the target package, dependency names, destination section, global context, and dry-run flag.
- `LocalManifest` performs mutable TOML editing.
- `DepTable` selects which dependency table path to edit.
- `MissingDependencyError` provides structured context for richer diagnostics.

## Control Flow
`remove` resolves the destination TOML table path from `DepTable`, loads the package manifest via `LocalManifest::try_new`, and iterates the requested dependency names. For each dependency it reports status, removes the entry from the selected table, and rewrites structured `MissingDependencyError` data into a command-oriented diagnostic with suggestions for `--dev`, `--build`, or `--target` when the dependency exists elsewhere. After each successful removal it calls `gc_dep` to drop now-unreferenced feature activations. Finally it either warns on dry run or persists the manifest.

## Dependencies
- Mutable TOML helpers in `crate::util::toml_mut::manifest`.
- Global shell/reporting from `GlobalContext`.
- Package metadata through `Package`.

## Integration Points
- Edits the manifest in place and relies on `LocalManifest` to preserve formatting/style as much as the mutable TOML layer allows.
- User-facing help text is synthesized from alternate dependency locations discovered by the TOML mutation layer.

## Risks
- Removal is section-sensitive; asking for the wrong table produces a helpful error, but still fails the whole operation.
- The command assumes dependency names are the manifest keys; renamed dependency edge cases are handled by the underlying mutable manifest machinery, not here.
- Feature garbage collection happens after each removal, so downstream behavior depends on `gc_dep` correctly identifying all remaining references.

## Test/Build Signals
The file’s main signal is whether `LocalManifest` can remove and then write the entry. Dry-run mode intentionally exercises the edit logic and diagnostics without persisting the result.
