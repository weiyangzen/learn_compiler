# Research: sources/cargo/src/cargo/util/toml_mut/manifest.rs

## Purpose
This module provides the editable-manifest abstraction used for in-place `Cargo.toml` modification. It wraps `toml_edit::DocumentMut`, exposes dependency-table navigation helpers, supports embedded script manifests with frontmatter insertion/replacement, and maintains feature-table consistency when dependencies are removed.

## Important APIs/Data Structures
- `DepTable`: identifies a dependency section by `DepKind` plus optional target triple; `to_table()` returns the TOML path segments.
- `Manifest`: lightweight editable wrapper around `toml_edit::DocumentMut` with table lookup and dependency-section enumeration helpers.
- `LocalManifest`: file-backed editable manifest containing absolute `path`, parsed `Manifest`, original raw text, and optional embedded-manifest metadata.
- `LocalManifest::try_new(path)`: loads and parses a manifest, including Rust script frontmatter extraction.
- `LocalManifest::write()`: writes the edited manifest back, reinserting frontmatter fences or replacing explicit frontmatter spans as needed.
- `LocalManifest::get_dependencies`, `insert_into_table`, `remove_from_table`, `get_dependency_tables_mut`, `gc_dep`.
- `Embedded`: distinguishes implicit insertion points from explicit frontmatter spans.
- `MissingDependencyError`: rich removal error carrying expected path plus nearest-name or alternate-table hints.

## Control Flow
`try_new` requires an absolute path, reads the file, and then branches on embedded-manifest handling. For embedded Rust scripts it parses frontmatter via `ScriptSource`, records where the manifest should be inserted or replaced, and feeds only the frontmatter TOML into `Manifest::from_str`. Non-embedded manifests parse directly as TOML.

Mutation flows through `LocalManifest`. `get_dependencies` enumerates all standard and target-specific dependency sections, then delegates entry parsing to `Dependency::from_toml`. `insert_into_table` ensures the target table exists, updates an existing dependency in place when present, or inserts a new TOML item otherwise. `remove_from_table` deletes the named dependency, drops the whole table if it becomes empty, and returns `MissingDependencyError` with same-name/closest-name hints if the dependency is absent.

Cleanup logic lives in `gc_dep`. After dependency removal it inspects the `[features]` table, computes whether the dependency still exists and whether it is optional or explicitly activated, then `fix_feature_activations` removes stale `dep`, `dep:` or weak dependency feature references and rewrites weak `dep?/feature` style activations when the dependency becomes required. `remove_array_index` preserves surrounding whitespace/comment decoration while deleting feature-array elements.

## Dependencies
- TOML editing through `toml_edit`.
- Cargo core types: `DepKind`, `FeatureValue`, `Features`, `Workspace`.
- Local dependency model from `toml_mut::dependency::Dependency`.
- Embedded-manifest/frontmatter helpers: `crate::util::frontmatter::ScriptSource` and `crate::util::toml::is_embedded`.
- Utility functions: `closest` for suggestions, `cargo_util::paths` for file I/O, `anyhow` for errors.

## Integration Points
- Serves as the main entrypoint for Cargo subcommands or helpers that edit manifests rather than fully normalize them.
- Delegates dependency parsing/serialization to `toml_mut::dependency`.
- Uses workspace/global context when enumerating dependencies so path-base resolution and workspace dependency forms can be parsed correctly.
- Embedded-manifest support aligns it with Cargo's Rust-script workflow rather than only traditional `Cargo.toml` files.

## Risks
- This code modifies user-authored TOML and tries to preserve formatting, comments, and frontmatter layout. Small mistakes can create user-visible churn or broken script files.
- `try_new` and `write` must keep embedded frontmatter spans consistent; off-by-one or newline bugs would corrupt script sources rather than just the manifest payload.
- Dependency cleanup is semantic, not purely textual. Incorrect `gc_dep` logic could remove valid feature activations or leave dangling ones that break builds later.
- `get_table_mut` implicitly creates tables during descent, which is convenient for insertion but increases the risk of accidentally materializing sections callers did not intend to write.

## Test/Build Signals
- The file has no inline tests, but its APIs are structured around observable file edits, suggesting reliance on higher-level integration tests for add/remove/update commands.
- Error paths are user-oriented: `MissingDependencyError` includes alternate-table and closest-name hints, indicating expected use in interactive CLI workflows.
- `write()` uses atomic file replacement via `cargo_util::paths::write_atomic`, which is a build/runtime signal that manifest edits are treated as durability-sensitive operations.
