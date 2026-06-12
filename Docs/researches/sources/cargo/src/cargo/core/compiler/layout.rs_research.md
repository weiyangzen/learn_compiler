# Research: sources/cargo/src/cargo/core/compiler/layout.rs

## Purpose
This file defines Cargo’s build-directory and artifact-directory layout logic. It computes canonical output locations, creates required directories, and acquires coarse-grained directory locks that prevent incompatible concurrent Cargo processes from trampling each other’s build state.

## Important APIs and Data Structures
`Layout` is the top-level container with optional `ArtifactDirLayout`, mandatory `BuildDirLayout`, and retained lock handles. `Layout::new` computes paths and acquires locks, while `prepare` ensures the relevant directories exist. `ArtifactDirLayout` exposes final-artifact paths like `dest`, `examples`, `doc`, and `timings`. `BuildDirLayout` exposes internal paths such as `deps`, `build`, `artifact`, `incremental`, `fingerprint`, `examples`, `tmp`, plus helper methods like `out_force_new_layout`, `build_script_execution`, `artifact`, `build_unit`, and `prepare_tmp`.

## Control Flow
`Layout::new` starts from workspace target/build roots, optionally appends a cross-compilation target, then appends the profile directory such as `debug` or `release`. It creates target roots, chooses old or new build layout based on `-Zbuild-dir-new-layout`, acquires build-directory and artifact-directory locks unless the path is on NFS, and returns a structured set of paths. Later, `prepare` lazily creates only the directories needed for the selected layout. The `BuildDirLayout` helpers then compute per-package or per-build-unit subpaths, switching behavior depending on whether the unstable new layout is enabled.

## Dependencies
The module depends on `Workspace`, `CompileTarget`, Cargo path helpers, `FileLock`, and `is_on_nfs_mount` to decide whether filesystem locking is safe. Path construction relies on `target_dir()` and `build_dir()` abstractions from the workspace layer.

## Integration Points
Nearly every compiler submodule depends on these paths. Fingerprinting uses `fingerprint()` and build roots, rustdoc uses the artifact doc directory, build scripts use `build_script()` and `build_script_execution()`, and fine-grained locking builds on the lock files created here.

## Risks
The module explicitly distinguishes public artifact layout from internal build layout, so changes to artifact paths are effectively compatibility-sensitive. NFS mounts disable locking, trading safety for portability. The unstable new build-unit layout introduces dual-path behavior that downstream code must respect, and any feature that hardcodes legacy paths becomes a migration hazard.

## Test and Build Signals
No inline tests are present. The strongest runtime signals are the directory trees and lock files that appear under target/build roots, including `.cargo-lock`, `.cargo-build-lock`, and `.cargo-artifact-lock`, plus successful directory creation during build startup.
