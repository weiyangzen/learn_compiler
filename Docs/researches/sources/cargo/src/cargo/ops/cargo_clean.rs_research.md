# Research: sources/cargo/src/cargo/ops/cargo_clean.rs

## Purpose
This module implements `cargo clean`. It supports whole-target-directory deletion, profile-scoped cleanup, doc-only cleanup, and package-specific artifact removal while trying to avoid deleting unrelated files.

## Important APIs/Data Structures
- `CleanOptions<'gctx>` captures command configuration: selected packages, targets, profile selection, `--doc`, `--dry-run`, and whether `--target-dir` was explicitly supplied.
- `CleanContext<'gctx>` owns cleanup execution state, progress reporting, and summary counters for removed files, directories, and bytes.
- `clean(ws, opts)` is the main entry point. It validates the target directory, dispatches doc-only/full/package-specific cleanup, and prints a summary.
- `clean_specs` handles the hard case of deleting artifacts for specific packages by resolving package IDs, computing layouts, and matching generated files.
- `DirectoriesToClean` batches per-directory filename matches before deletion to reduce repeated directory scans.
- `CleaningProgressBar` plus `CleaningFolderBar`/`CleaningPackagesBar` abstract progress reporting for large deletions.

## Control Flow
`clean` begins by deriving `target_dir` and `build_dir` from the workspace and constructing a `CleanContext`. Before deleting anything, it checks that the target directory is not a normal file. If the user explicitly passed `--target-dir`, it also validates the `CACHEDIR.TAG` signature with `validate_target_dir_tag`; failure aborts cleanup to avoid accidental removal of arbitrary directories.

The command then branches by mode. `--doc` forbids package selection and simply removes `target/doc`. Otherwise, it materializes the effective profile layout with `Profiles::new`, optionally narrows both target and build directories to the requested profile, and chooses between whole-directory deletion and package-specific cleanup.

Whole-directory cleanup calls `remove_paths` on the selected directories and lets `CleanContext::rm_rf` recursively walk and remove each entry. Package-specific cleanup is more involved. `clean_specs` resolves requested target kinds, target metadata, workspace resolution, and package matches, then computes host/target layouts. It warns that version and URL qualifiers in `-p` specs are ignored, resolves package spec matches, and errors with edit-distance suggestions if no package matches.

Artifact matching depends on Cargo's active build directory layout. Under the new layout, it removes build-unit directories, uplifted artifacts, dep-info, and incremental directories by deriving filenames from `rustc_outputs`. Under the legacy layout, it separately cleans fingerprint directories, build script outputs, dependency artifacts, uplifted copies, dep-info files, split-debuginfo side files, and incremental state. Matched entries are staged through `DirectoriesToClean`, then deleted by `rm_rf_all`.

`CleanContext::rm_rf` is the common deletion engine. It tolerates missing paths, supports dry-run output, counts removed bytes/files/directories, and uses `walkdir` plus `paths::remove_dir_all` for recursive deletion. `display_summary` emits the final `Removed` or `Summary` line and an extra dry-run warning.

## Dependencies
- Uses workspace/compiler metadata such as `CompileKind`, `CompileMode`, `Layout`, `RustcTargetData`, `Profiles`, and target kinds to derive artifact names.
- Uses resolver APIs via `ops::resolve_ws` and `PackageIdSpec` matching for package-specific cleanup.
- Uses filesystem helpers from `cargo_util::paths`, `std::fs`, and `walkdir`.
- Uses reporting primitives from the shell/report subsystem for warnings, status lines, and hard-stop safety reports.

## Integration Points
- Consumes the same artifact naming/layout logic that compilation uses, so clean behavior tracks Cargo's build layout evolution.
- Honors workspace `target-dir`/`build-dir` configuration and profile naming from the profile subsystem.
- Supports CLI safety around explicit `--target-dir` by requiring `CACHEDIR.TAG`, integrating with cache-directory conventions rather than blind deletion.

## Risks
- Package-specific cleanup is tightly coupled to artifact naming conventions and layout internals. Any change in output filenames or directory structure can leave stale files behind or remove the wrong files.
- New-layout and legacy-layout branches duplicate conceptual logic, so behavioral drift is possible.
- The code intentionally ignores some missing/inaccessible paths and warns instead of failing, which improves resilience but can hide partial cleanup.
- `--doc` still does not support `-p`; the file documents this as a known limitation.
- Byte counts are approximate and can overcount hard links or undercount filesystem block usage.

## Test/Build Signals
- Strong command-level signals include explicit error reports for unsafe directories, invalid `CACHEDIR.TAG`, unsupported `--doc -p`, and package-spec misses with suggestions.
- Dry-run mode exercises traversal and matching without deletion and ends with `no files deleted due to --dry-run`.
- Summary output (`Removed` or `Summary`) gives deterministic coverage for file count and byte count behavior.
- No inline tests live in this file; correctness depends on integration coverage against Cargo's actual artifact layouts and resolver/package-spec interactions.
