# Research: sources/cargo/src/cargo/ops/cargo_package/vcs.rs

## Purpose
Supplies Git-specific repository state checks for `cargo package`. It determines whether the package is inside a Git worktree, warns about symlink checkout issues, records commit and dirty-state metadata for `.cargo_vcs_info.json`, and rejects dirty trees unless `--allow-dirty` was passed.

## Important APIs/Data Structures
- `VcsInfo` is the serialized packaging-side VCS payload.
- `GitVcsInfo` stores the HEAD SHA and optional dirty flag.
- `check_repo_state` is the entry point used by packaging.
- Helper functions `git`, `collect_statuses`, `status_submodules`, `dirty_files_outside_pkg_root`, and `configure_dirwalk` perform status collection and filtering.

## Control Flow
`check_repo_state` discovers a Git repository with `gix`, verifies there is a workdir and a non-ignored `Cargo.toml`, warns about symlink-related checkout hazards, and calls `git`. `git` gathers dirty and untracked files under the package root, descends into submodules, checks included files that live outside the package root, and either returns `GitVcsInfo` with HEAD SHA plus dirty state or errors with a detailed dirty-file list when `allow_dirty` is false.

Status gathering uses `gix`’s tree/index/worktree iterators with pathspec narrowing. `dirty_files_outside_pkg_root` intentionally re-checks files like external readmes, license files, symlink targets, and the workspace root manifest because they can change packaged output even when outside the package directory.

## Dependencies
- `gix` for repository discovery, index/exclude checks, status walking, path conversions, and submodule access.
- Packaging context types: `Package`, `Workspace`, `PackageOpts`, `PathEntry`, `GlobalContext`.
- Cargo path utilities and terminal reporting.

## Integration Points
- Called from `cargo_package::prepare_archive`.
- Feeds `GeneratedFile::VcsInfo` content in the final crate archive.
- Uses source-file information from `PathSource::list_files` to align Git cleanliness checks with the actual packaged file set.

## Risks
- The module only handles Git; non-Git VCS states are treated as effectively clean because packaging metadata only supports this path here.
- Dirty detection for files outside the package root is intentionally conservative and can surprise users working in monorepos.
- The error path depends on `gix` status semantics, especially around ignored files, symlink handling, and submodules.
- Missing or malformed repo state falls back to “no VCS info” in several branches to preserve historical behavior.

## Test/Build Signals
The key signal is whether `check_repo_state` returns `Some(VcsInfo)`, `None`, or an error. Warnings are emitted for ignored manifests, missing workdirs, and potential symlink mis-checkouts; hard failures occur when dirty included files exist and `--allow-dirty` is not set.
