# Research: sources/cargo/crates/cargo-util/src/paths.rs
## Purpose
- Provides Cargo's cross-platform path and filesystem utility layer: path normalization, executable lookup, resilient file I/O, directory traversal helpers, timestamp helpers, deletion/link/copy logic, and backup/indexing exclusion helpers.

## Important APIs/data structures
- Public path/environment helpers include `join_paths`, `dylib_path_envvar`, `dylib_path`, `normalize_path`, `resolve_executable`, `path2bytes`, `bytes2path`, and `ancestors` with `PathAncestors`.
- File I/O helpers include `metadata`, `symlink_metadata`, `read`, `read_bytes`, `write`, `write_atomic`, `write_if_changed`, `append`, `create`, `open`, `mtime`, and `mtime_recursive`.
- Mutation helpers include `create_dir_all`, `remove_dir_all`, `remove_dir`, `remove_file`, `link_or_copy`, `copy`, `set_file_time_no_err`, `strip_prefix_canonical`, `create_dir_all_excluded_from_backups_atomic`, and `exclude_from_backups_and_indexing`.
- Internal helpers handle permission fixes, symlink-aware removal, macOS Time Machine exclusion, Windows content-index exclusion, and cachedir tagging.

## Control flow
- Most wrappers call std APIs and add richer contextual errors with `anyhow::Context`.
- `normalize_path` rewrites component streams without resolving symlinks, preserving relative `..` when required.
- `write_atomic` optionally follows a symlink target, copies Unix permission bits from the existing file, writes through a temp file in the target directory, and persists atomically.
- `mtime_recursive` walks a directory tree, follows symlinks, and computes the maximum mtime while degrading gracefully on inaccessible entries.
- Deletion helpers recursively remove directories without following symlinks and retry file removal after clearing readonly permissions when permission denied.
- `link_or_copy` prefers symlink/hardlink/copy-on-write strategies depending on source type and platform, then falls back to plain `fs::copy` when linking fails.
- Backup/indexing helpers create temporary directories, mark them excluded from backups or indexing, then rename atomically into place to avoid partially configured cache directories.

## Dependencies
- Uses `anyhow`, `filetime`, `tempfile`, `walkdir`, `same-file`, `tracing`, and std filesystem/path APIs.
- Unix code depends on `libc`; macOS exclusion code depends on `core-foundation`; Windows indexing and symlink-removal paths depend on `windows-sys`.

## Integration points
- This is a foundational utility module for Cargo's filesystem interactions, cache management, temp artifacts, and path handling.
- Works closely with OS-specific platform behavior, especially around permissions, symlinks, and backup/indexing metadata.
- Environment-variable hooks like `__CARGO_TEST_ROOT` and `__CARGO_TEST_TTY_WIDTH_DO_NOT_USE_THIS` indicate coordination with broader Cargo test infrastructure.

## Risks
- Many helpers intentionally trade strictness for pragmatism, for example `normalize_path` not resolving symlinks and `strip_prefix_canonical` ignoring canonicalization failures.
- Cross-platform divergence is substantial; correctness can differ between Unix, Windows, macOS, and network filesystems.
- `write_atomic` assumes parent/file-name presence and follows symlinks to targets, which is useful but can surprise callers.
- Recursive remove and mtime traversal are race-prone by nature and explicitly tolerate some errors, so callers should not assume snapshot consistency.

## Test/build signals
- Unit tests cover path normalization, basic writes, atomic writes, Unix permission preservation, and several filesystem edge cases in the remainder of the file.
- Build signals rely heavily on target-specific compilation paths and OS-specific APIs.
- The abundance of contextual errors and tracing hooks suggests this module is expected to be debugged in production scenarios when platform behavior diverges.
