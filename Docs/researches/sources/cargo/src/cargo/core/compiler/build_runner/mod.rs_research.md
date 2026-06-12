# Research: sources/cargo/src/cargo/core/compiler/build_runner/mod.rs

## Purpose
This file owns the mutable state for a Cargo build execution. It bridges static planning from `BuildContext` into actual build preparation, job scheduling, build-script/environment propagation, collision checks, and final `Compilation` results.

## Important APIs/data structures
- `BuildRunner<'a, 'gctx>`: mutable build orchestrator containing `Compilation`, build-script state, fingerprint caches, LTO decisions, output-file mapping, and locking/jobserver state.
- `BuildRunner::new`, `dry_run`, and `compile`: primary lifecycle entrypoints.
- State maps/sets with build significance: `build_script_outputs`, `build_explicit_deps`, `fingerprints`, `compiled`, `build_scripts`, `lto`, `metadata_for_doc_units`, `failed_scrape_units`.
- `files: Option<CompilationFiles>`: lazily initialized artifact/layout model.
- Artifact collectors and query helpers: `collect_tests_and_executables`, `collect_doc_merge_info`, `get_executable`, `outputs`, `unit_deps`, `find_build_script_units`, `find_build_script_metadatas`, `get_run_build_script_metadata`, `unit_output`, `sbom_output_files`.
- Validation helpers: `check_collisions`, `record_units_requiring_metadata`, `only_requires_rmeta`, `rmeta_required`, `compute_metadata_for_doc_units`.

## Control flow
`BuildRunner::new` initializes jobserver access, creates an empty `Compilation`, and sets up per-build caches and synchronization structures. `dry_run` acquires the shared package-cache lock, computes LTO decisions, prepares units/layouts, runs collision checks, and collects visible outputs without executing the job queue.

`compile` performs the real build pipeline. It acquires the same shared cache lock, creates the `JobQueue`, computes LTO, prepares units and filesystem layouts, builds custom-build dependency maps, checks collisions, computes doc metadata, optionally validates prior rustdoc merge fingerprints, and then recursively enqueues root compilation with `super::compile`. After queue construction it clears memoized fingerprint hashes, executes the queue, injects `OUT_DIR` into `Compilation.extra_env` for root packages with build scripts, collects rustdoc merge inputs, assembles test/binary/cdylib outputs, constructs doctest invocations, emits dep-info, and finally folds build-script env/native-library paths into the returned `Compilation`.

## Dependencies
- Internal compiler modules: `compilation`, `custom_build`, `fingerprint`, `job_queue`, `layout`, `lto`, `unit_graph`, `artifact`, `locking`.
- Cargo core types: `PackageId`, `Unit`, `CompileKind`, `CompileMode`, `UserIntent`, `Executor`.
- Concurrency and I/O helpers: `jobserver::Client`, `Arc<Mutex<_>>`, `filetime::FileTime`, `paths`, reporting utilities.

## Integration points
- `compilation.rs` provides the process/environment result object stored in `self.compilation`.
- `build_runner/compilation_files.rs` provides all output-path, metadata, and layout computations through `self.files()`.
- `custom_build.rs` fills `build_script_outputs`, `build_scripts`, and `build_explicit_deps`, which this file later uses for doctest/env propagation.
- `fingerprint` logic depends on `rmeta_required`, per-unit output paths, and memoization clearing.
- Higher-level compile entrypoints receive the fully populated `Compilation` returned here.

## Risks
- The execution path mixes planning and post-processing; ordering mistakes can produce stale env propagation or incomplete output discovery.
- Build-script data is shared via `Arc<Mutex<...>>`; panics or logic bugs around metadata IDs can poison cross-unit state.
- Collision handling intentionally preserves some historical behavior, so name conflicts can surface as warnings rather than hard errors outside doc cases.
- `prepare` populates `deps_output` differently for old and new layouts; consumers must match that expectation.
- `compute_metadata_for_doc_units` relies on best-effort matching between doc/check units, which is subtle when multiple related units exist.

## Test/build signals
- The file contains explicit dry-run parity requirements with `compile`, which is a strong maintenance signal.
- It emits structured warnings for artifact collisions and hard errors for doc-name conflicts, showing this code is part of Cargo's user-facing diagnostics path.
- Rustdoc merge support, doctest assembly, and SBOM/doc-parts handling indicate integration with unstable and newer build features that require regression coverage.
