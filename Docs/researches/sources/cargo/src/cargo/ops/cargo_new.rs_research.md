# Research: sources/cargo/src/cargo/ops/cargo_new.rs

## Purpose
Implements `cargo new` and `cargo init`. The file validates package names and paths, infers or honors project kind and VCS settings, writes starter manifests and source files, manages ignore files, and opportunistically integrates a newly created package into an enclosing workspace.

## Important APIs/Data Structures
- `VersionControl` models supported repository backends: Git, Hg, Pijul, Fossil, or none.
- `NewOptions` is the CLI-facing configuration for project creation.
- `NewProjectKind` distinguishes binary vs library packages.
- `SourceFileInformation` and `MkOptions` carry the discovered or planned source file layout into the writer path.
- `CargoNewConfig` reads `[cargo-new]` configuration, mainly the default VCS choice.
- `IgnoreList` abstracts VCS-specific ignore-file formatting and merge behavior.
- Key helpers include `check_name`, `detect_source_paths_and_types`, `mk`, `update_manifest_with_inherited_workspace_package_keys`, and `update_manifest_with_new_member`.

## Control Flow
`new` requires a non-existent destination, derives the package name from the path unless overridden, validates the name, plans a single default source file, and delegates all filesystem writes to `mk`. `init` works against an existing directory: it scans existing source files, derives or validates the package kind, detects local VCS markers when the CLI does not force one, and then calls `mk`.

`mk` is the central constructor. It resolves the final VCS choice from CLI/config/existing repo context, initializes the repository if needed, writes ignore files, builds a `toml_edit::DocumentMut` manifest, optionally inherits workspace package keys and lints from an enclosing root manifest, may append the new member to `[workspace.members]`, writes `Cargo.toml`, creates missing source files, tries `rustfmt` on them, validates the result by constructing a `Workspace`, and emits a documentation note.

## Dependencies
- Cargo core types: `Edition`, `Workspace`.
- Cargo utilities: VCS repo initializers, `restricted_names`, `find_root_manifest_for_wd`, path helpers, and shell/reporting.
- Manifest/schema crates: `cargo_util_schemas::manifest::PackageName`, `toml_edit`.
- External helpers: `home_dir`, `pathdiff`, `glob`, and `serde`.

## Integration Points
- Writes `Cargo.toml`, `src/main.rs` or `src/lib.rs`, and VCS ignore files.
- Interacts with workspace manifests by inheriting `[workspace.package]` keys, enabling workspace lints, and updating `[workspace.members]`.
- Uses VCS backend wrappers from Cargo utilities rather than invoking tools directly.
- Calls `Workspace::new` as a final structural validation hook.

## Risks
- Workspace auto-integration is best-effort; invalid or unusual root manifests are skipped silently except for warnings, so behavior can differ by manifest shape.
- Existing source-file detection can force kind changes or reject multi-library situations, which is correct but easy to misread when initializing non-empty directories.
- Name validation mixes package-name rules, Rust keyword checks, and binary artifact conflicts; edge cases are concentrated here.
- Ignore-file merge logic preserves existing files but comments duplicates only for some VCS formats, so output shape varies across backends.

## Test/Build Signals
The file embeds default starter code for both bin and lib packages, including a unit test for new libraries. It explicitly runs `rustfmt` on created source files when available, validates the generated package via `Workspace::new`, and has an internal-error escape hatch through `__CARGO_TEST_INTERNAL_ERROR` for test coverage of error plumbing.
