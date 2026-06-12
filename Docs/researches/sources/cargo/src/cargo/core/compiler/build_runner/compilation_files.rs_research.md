# Research: sources/cargo/src/cargo/core/compiler/build_runner/compilation_files.rs

## Purpose
This file defines Cargo's filesystem-facing model for compiler outputs. It computes stable per-unit metadata hashes, maps units to build/layout directories, and predicts every output file path Cargo expects rustc or build scripts to create.

## Important APIs/data structures
- `UnitHash(u64)`: hex-displayable stable identifier used in metadata, file names, and directory names.
- `Metadata`: stores `unit_id`, `c_metadata`, and booleans controlling whether `extra-filename` and package-directory hashing are applied.
- `CompilationFiles`: central mapping from `Unit` to layout directories, metadata, and lazily-computed `OutputFile` lists.
- `OutputFile`: path-level artifact descriptor with `path`, optional `hardlink`, optional `export_path`, and `FileFlavor`.
- `CompilationFiles::{output_dir,deps_dir,build_script_dir,build_script_run_dir,build_script_out_dir,fingerprint_dir,incremental_dir}`: directory derivation API.
- `metadata_of` / `compute_metadata`: recursive metadata-hash engine.
- `use_extra_filename` and `use_pkg_dir`: policy functions for when hashes appear in filenames or directories.

## Control flow
`CompilationFiles::new` starts from build roots, recursively visits dependencies via `metadata_of`, precomputes `Metadata` for every reachable `Unit`, and creates `OnceCell` slots for deferred output-file computation. Directory helpers then derive paths by mode and target kind: docs route to artifact `doc/`, custom-build compilation and execution route into `build/`, artifacts use dedicated artifact subtrees, and most Rust outputs go through `deps/`.

`compute_metadata` is the core algorithm. It gathers dependency metadata recursively, hashes Cargo's metadata format version, package identity, enabled features, profile, compile mode, LTO state, compile kind fingerprint, target name/kind, rustc version, workspace wrapper state, optional `__CARGO_DEFAULT_LIB_METADATA`, and `is_std`. For host artifacts under `target-applies-to-host=false`, it also hashes whether host and target configs diverge. It then forks that shared hash into `c_metadata` and `unit_id`, mixing sorted dependency hashes into each, and conditionally hashing effective rustflags/rustdocflags only into `unit_id` while trying to avoid `--remap-path-prefix` harming reproducibility. Filename and package-directory hashing policies are then chosen by mode, layout flag, crate type, target triple, source locality, and the libstd override env var.

## Dependencies
- Build-graph and compiler types: `BuildRunner`, `BuildContext`, `Unit`, `CompileKind`, `CompileMode`, `CompileTarget`, `CrateType`, `FileType`, `Target`, `TargetKind`, `Layout`.
- Workspace/config helpers: `Workspace`, `OnceCell`, `Arc`, `StableHasher`, `util::short_hash`.
- Rustc output semantics come from `TargetInfo::rustc_outputs`.

## Integration points
- `build_runner/mod.rs` stores one `CompilationFiles` instance and uses it for directory preparation, output enumeration, SBOM lookup, collision checking, and build-script metadata IDs.
- `custom_build.rs` uses build-script path helpers like `build_script_dir`, `build_script_run_dir`, and `build_script_out_dir`.
- Fingerprinting and dep-info generation consume `fingerprint_dir` and `message_cache_path`.
- Downstream command launching depends on consistent `unit_id` / `c_metadata` because those hashes drive `-C extra-filename`, symbol disambiguation, and artifact reuse.

## Risks
- Metadata under-hashing causes artifact aliasing and cache corruption; over-hashing preserves correctness but wastes space and rebuilds.
- The file deliberately excludes some inputs such as mtimes and usually excludes raw rustflags from `c_metadata`; that separation is subtle and easy to regress.
- Reproducibility handling around `--remap-path-prefix` is heuristic rather than structured parsing.
- Layout behavior diverges between legacy and `build_dir_new_layout`, so callers must use the right helper.
- Several branches use `unreachable!`/`assert!` based on assumptions from earlier graph construction.

## Test/build signals
- The comments are explicit about cache-invalidation goals, reproducible-build constraints, and known platform exceptions like MSVC and Emscripten.
- `METADATA_VERSION` provides a manual build-structure invalidation lever.
- The code includes defensive panics for impossible artifact kinds and special handling for doc/doctest paths, indicating these cases are sensitive to regressions in the surrounding build graph.
