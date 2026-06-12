# Research: sources/cargo/src/cargo/util/toml_mut/dependency.rs

## Purpose
This module models editable manifest dependencies for Cargo's in-place TOML mutation utilities. It can parse dependency entries from `toml_edit`, represent registry/path/git/workspace sources in a structured way, convert them back into TOML while preserving formatting where possible, and derive queryable Cargo dependency objects.

## Important APIs/Data Structures
- `Dependency`: editable dependency model carrying `name`, `optional`, `public`, `features`, `default_features`, `inherited_features`, `source`, `registry`, and `rename`.
- `Dependency::from_toml(...)`: parses a manifest dependency entry from either shorthand string form or table form.
- `Dependency::to_toml(...) -> CargoResult<toml_edit::Item>`: serializes the dependency back into compact string or inline-table TOML.
- `Dependency::update_toml(...)`: mutates an existing TOML item in place, reusing decoration and removing stale source fields.
- `Dependency::source_id(...)` and `Dependency::query(...)`: bridge editable dependencies back into Cargo `SourceId` or core dependency queries.
- `Source`: tagged enum over `RegistrySource`, `PathSource`, `GitSource`, and `WorkspaceSource`.
- `MaybeWorkspace<T>`: result wrapper for operations that may resolve to a workspace-inherited dependency rather than an external source.

## Control Flow
`from_toml` branches on dependency syntax. A bare string becomes a registry dependency with only a version requirement. A table form inspects `package` for renames, then resolves one primary source from `git`, `path`, `version`, or `workspace`. Path dependencies optionally honor a `base` key through `lookup_path_base`, making paths relative either to a named base or the crate root. It then parses secondary keys such as `registry`, `default-features`, `features`, `optional`, and `public`, rejecting unsupported spellings like `default_features` or malformed value types.

`to_toml` chooses a minimal representation when possible. Pure registry dependencies with only a version emit a string value; workspace-only dependencies with no extra fields emit a dotted inline table containing `workspace = true`; everything else becomes an inline table populated from the active `Source` plus optional rename, registry, feature, optional, and public flags. Path serialization uses `path_field` to compute a relative path from either the crate root or a configured base.

`update_toml` handles the in-place edit case. For simple existing forms it regenerates the item wholesale while copying decoration. For richer tables it overwrites only relevant keys, removes source keys that no longer apply, preserves existing value decoration, sorts extended features if the original array was already sorted, and toggles dotted/inline style when workspace or option flags require it.

## Dependencies
- TOML editing APIs from `toml_edit`, especially `Item`, `InlineTable`, `TableLike`, and `KeyMut`.
- Cargo core types: `SourceId`, `Summary`, `Features`, `GitReference`, and dependency parsing helpers.
- Path-base support from `cargo_util_schemas::manifest::PathBaseName` and `crate::util::toml::lookup_path_base`.
- Utility crates: `indexmap::IndexSet`, `itertools`, `pathdiff`, `anyhow`.
- Local manifest editing helper `str_or_1_len_table` from `toml_mut::manifest`.

## Integration Points
- Consumed by `toml_mut::manifest::LocalManifest` for reading, adding, updating, and removing dependencies in editable manifests.
- Connects mutable TOML representation to Cargo's dependency-resolution layer through `source_id`, `query`, and `From<Summary>`.
- Supports workspace-relative path editing through `GlobalContext`, workspace root, and unstable path-base lookups.
- Produces TOML shapes that downstream manifest writes persist via `write_atomic`.

## Risks
- In-place mutation tries to preserve formatting and comments, so incorrect decoration handling can produce noisy diffs or malformed TOML even when semantic edits are correct.
- Source selection is mutually exclusive and stateful; missing removal of stale keys during updates could leave ambiguous or invalid dependency entries.
- Relative path handling depends on absolute roots and optional named bases. A mismatch between parse-time and write-time roots would silently rewrite dependency paths incorrectly.
- Feature merging preserves original sort order heuristically, which is convenient but can surprise callers expecting deterministic canonical formatting in all cases.

## Test/Build Signals
- There are no inline tests in this file, but the implementation includes strong runtime checks such as absolute-path assertions in `to_toml` and explicit type-validation errors in `from_toml`.
- The file is tightly coupled to `toml_edit`, so successful builds implicitly validate a significant amount of API compatibility with the TOML mutation layer.
- `From<Summary>` and `query()` show that this code is expected to round-trip with Cargo's dependency-resolution model, making integration tests around add/remove/update workflows especially important.
