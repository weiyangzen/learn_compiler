# Research: sources/cargo/src/cargo/sources/path.rs

## Purpose
`path.rs` implements Cargo's filesystem-backed source types and file-discovery logic. `PathSource` represents exactly one package at a directory root, while `RecursivePathSource` discovers multiple packages under a tree. The file also contains Cargo's logic for deciding which files belong to a package, including git-aware traversal and duplicate-package handling.

## Important APIs/data structures
- `PathSource<'gctx>` stores a single root path, `SourceId`, cached `Package`, and `GlobalContext`.
- `RecursivePathSource<'gctx>` stores a root path, `SourceId`, lazy-load flag, `PackageId -> Vec<Package>` map, duplicate-warning tracking, and `GlobalContext`.
- `PathEntry` wraps `PathBuf` with lightweight file metadata:
  - exact file kind
  - whether the path is under a symlinked directory
  - whether a file may actually be a plain-text symlink checkout
- Key helpers:
  - `list_files` / `_list_files`
  - `discover_gix_repo`
  - `list_files_gix`
  - `list_files_walk`
  - `last_modified_file`
  - `read_packages`
  - `nested_paths`
  - `read_nested_packages`
  - `first_package`

## Control flow
`PathSource` lazily reads one manifest from `<path>/Cargo.toml` via `ops::read_package`. `RecursivePathSource` lazily calls `read_packages`, which recursively walks directories, skips hidden directories, git submodules, and `target` trees, and reads manifests into a `PackageId -> Vec<Package>` map. If multiple packages share an ID, `first_package` chooses the first one and emits a warning for additional publishable duplicates.

File listing starts at `list_files`. It builds include/exclude matchers from manifest `include` and `exclude`, then prefers `discover_gix_repo` plus `list_files_gix` when the package root is tracked in a git repo and no explicit `include` list disables that optimization. The git path traverses tracked, untracked-matching, and selected `target/` index entries, suppresses subpackages discovered by nested `Cargo.toml` files, recurses into sub-repositories and submodules with git-aware traversal, and preserves symlink-related metadata.

If git-aware traversal is not available, `list_files_walk` performs a `WalkDir` traversal with symlink following, filtering, subpackage skipping, root `target/` skipping, loop-warning recovery, and graceful degradation on I/O errors by emitting `PathEntry` values of type `Other`.

Fingerprinting for both source types is based on the most recently modified listed file. Nested package discovery additionally inspects manifest `path=` dependencies through `nested_paths`, recursively loading those paths for non-registry sources and tolerating malformed/broken nested packages for git sources.

## Dependencies
- Manifest/package loading: `ops`, `read_manifest`, `EitherManifest`, `Manifest`, `Package`.
- Source abstractions: `IndexSummary`, `MaybePackage`, `QueryKind`, `Source`.
- Filesystem and ignore tooling: `walkdir`, `ignore::gitignore`, `filetime`, `cargo_util::paths`.
- Git-aware traversal: `gix` index and dirwalk APIs.
- Diagnostics through `tracing`, shell warnings, and `anyhow`.

## Integration points
- `DirectorySource` uses `PathSource` to load vendored packages.
- `GitSource` uses `RecursivePathSource` to expose crates from checked-out repositories.
- `cargo vendor` depends on `list_files` semantics when copying non-registry sources.
- Package fingerprinting and file enumeration affect rebuild detection and packaging-like behaviors.

## Risks
- File selection is complex and context-sensitive; behavior differs between git-backed and plain filesystem traversal.
- Duplicate package IDs under a recursive tree are only warned about, not rejected, which can hide ambiguity.
- Broken nested `path=` dependencies are ignored for git sources to improve resilience, but that can mask repository problems.
- Symlink handling is nuanced and intentionally conservative; platform differences can still produce edge cases.
- Fingerprinting uses only the latest `mtime`, so equal timestamps or coarse filesystem resolution can weaken change detection.

## Test/build signals
There are no local unit tests in this file. Confidence comes from extensive defensive comments, issue references, and the fact that these routines underpin common Cargo behaviors such as path dependencies, git dependencies, vendoring, and packaging-related file selection.
