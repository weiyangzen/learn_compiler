# Research: sources/cargo/src/cargo/ops/cargo_compile/mod.rs

## Purpose
This module is Cargo's main front end for compilation-oriented commands such as `build`, `check`, `test`, `bench`, `doc`, `rustc`, and related flows. It translates high-level CLI intent into a `BuildContext`, optionally emits a serialized unit graph, and otherwise runs the build through `BuildRunner`.

## Important APIs/Data Structures
- `CompileOptions` is the top-level configuration object. It bundles `BuildConfig`, feature selection, package selection, target filtering, extra rustc/rustdoc arguments, rustdoc private-item control, and optional MSRV honoring.
- `compile`, `compile_with_exec`, and `compile_ws` are the public execution entry points. `compile` uses `DefaultExecutor`, `compile_with_exec` adds executor injection, and `compile_ws` suppresses parse-warning denial handling and performs the actual pipeline.
- `create_bcx` is the core front-end routine. It resolves packages and features, constructs root units and the unit graph, validates paths/MSRV, and produces `BuildContext`.
- Supporting logic includes `print`, `validate_target_path_as_source_file`, `rebuild_unit_graph_shared`, `traverse_and_share`, `remove_duplicate_doc`, `override_rustc_crate_types`, and `resolve_all_features`.
- The module re-exports `CompileFilter`, `FilterRule`, `LibRule`, and `Packages`, and delegates target/root selection to `unit_generator`.

## Control Flow
`compile_with_exec` first emits manifest parse diagnostics, then calls `compile_ws`, and finally enforces `build.warnings = "deny"` by checking `compilation.lint_warning_count`. `compile_ws` initializes a `UnitInterner`, optionally starts a `BuildLogger`, builds a `BuildContext` with `create_bcx`, and then either emits a serialized unit graph, runs automatic GC, performs a dry run, or compiles via `BuildRunner`.

`create_bcx` is the main orchestration function. It validates environment misuse (`RUST_FLAGS` vs `RUSTFLAGS`, `RUSTDOC_FLAGS` vs `RUSTDOCFLAGS`), constructs `RustcTargetData`, expands selected packages into package ID specs, and decides whether dev units are needed based on command intent and doc-scrape-example requirements.

It then resolves the workspace with feature selection through `ops::resolve_ws_with_opts`, optionally augments the package set with `-Zbuild-std`, maps the selected specs back to concrete packages, validates package/profile compatibility, and computes an explicit host target representation for later graph normalization.

For each `SpecsAndResolvedFeatures` slice, it builds a `UnitGenerator`, generates root units, optionally overrides crate types, optionally generates docscrape units, optionally generates standard-library roots, and expands those roots into a full dependency graph via `build_unit_dependencies`. After all slices are processed, it deduplicates doc units when necessary, then rebuilds the unit graph with `rebuild_unit_graph_shared`.

That graph-rebuild phase is a second-pass optimizer/canonicalizer. `traverse_and_share` walks the original graph recursively, computes a dependency hash, canonicalizes host-equivalent target kinds back to `CompileKind::Host`, opportunistically adjusts `strip` and host debuginfo settings, and optionally marks non-compile-time dependencies skippable for `--compile-time-deps`. The resulting graph is smaller and safer to execute.

Back in `create_bcx`, the module logs the final unit graph, attaches extra compiler args when allowed, injects `--document-private-items` for doc units, validates every root target source path, enforces MSRV against the selected `rustc` when requested, and finally constructs `BuildContext::new`.

`remove_duplicate_doc` is a targeted workaround for rustdoc filename collisions. It removes non-root duplicate doc units using host/target and newest-version heuristics, then prunes dangling edges and orphan nodes. `resolve_all_features` computes a package's own and dependency feature namespace so target `required-features` checks can treat `dep/feature` entries as available.

## Dependencies
- Deeply integrated with compiler structures: `BuildConfig`, `BuildContext`, `BuildRunner`, `Compilation`, `Unit`, `UnitGraph`, `TargetInfo`, `Profiles`, `RustcTargetData`, and standard library support.
- Depends on resolver state, feature resolution, and workspace/package-set loading from `ops::resolve`.
- Uses `unit_generator` for root-unit creation and `build_unit_dependencies` for graph expansion.
- Uses shell/report/logging helpers for warnings, path diagnostics, and structured build logs.

## Integration Points
- This is the central bridge between Cargo CLI intent and the lower-level compiler runner.
- `cargo doc`, `cargo install`, and other subcommands reuse this module by passing specialized `CompileOptions`.
- Build logging hooks emit `BuildStarted`, resolution timing, and per-unit registration records for external log consumers.
- The unit graph serializer path supports tools that inspect Cargo's dependency/unit scheduling without executing the build.

## Risks
- The module coordinates many policy decisions in one place: target filtering, feature resolution, host/target canonicalization, doc scraping, build-std, extra rustc args, and MSRV enforcement. Changes in one subsystem can easily destabilize another.
- `rebuild_unit_graph_shared` deliberately mutates unit identity semantics after graph creation. Any mismatch between hashing/canonicalization and dependency-feature behavior could cause unwanted unit sharing.
- `remove_duplicate_doc` is explicitly heuristic and does not solve all doc-collision cases.
- Extra rustc/rustdoc argument paths panic or error if more than one root target is selected, so callers must carefully constrain target selection.
- Path validation only runs on root units; dependency target path issues rely on earlier manifest parsing or later build failures.

## Test/Build Signals
- The module emits strong observable signals: parse-diagnostic emission, environment-variable warnings, serialized unit-graph output, path-based error reports, doc-dup cleanup logging, and MSRV error messages.
- Dry-run handling is first-class via `BuildRunner::dry_run`, enabling build-plan coverage without execution.
- `BuildLogger` integration records phase timing and per-unit metadata, which is useful for tooling and regression detection.
- No inline tests appear in this file; behavioral confidence depends on Cargo's integration test suite covering build graph shape, feature resolution, host sharing, docs, and install/doc subcommand reuse.
