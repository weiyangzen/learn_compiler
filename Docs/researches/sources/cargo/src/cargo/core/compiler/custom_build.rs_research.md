# Research: sources/cargo/src/cargo/core/compiler/custom_build.rs

## Purpose
This file implements Cargo's custom build-script pipeline: deciding when a build script must run, constructing its runtime environment, parsing its stdout protocol, persisting previous outputs, and computing transitive build-script linking metadata for dependent units.

## Important APIs/data structures
- `BuildOutput`: parsed build-script result containing library paths/links, linker args, cfgs, env vars, metadata, rerun triggers, and log messages.
- `BuildScriptOutputs`: thread-shareable map from `RunCustomBuild` `UnitHash` to `BuildOutput`.
- `BuildScripts`: transitive linking model with `to_link`, dedup state, and host-plugin dependency tracking.
- `BuildDeps`: persisted rerun-if metadata from prior build-script output.
- `LibraryPath`: distinguishes build-directory library search paths from external ones to preserve linker precedence.
- `LinkArgTarget`: target selector for `cargo::rustc-link-arg-*` directives.
- Main entrypoints: `prepare`, `build_map`, `BuildOutput::parse`, `BuildOutput::parse_file`, `BuildDeps::new`.

## Control flow
`prepare` is the high-level gate: if overridden output already exists for the build-script metadata ID, Cargo skips execution and only prepares fingerprint tracking; otherwise it delegates to `build_work`. `build_work` locates the compiled build-script unit, derives executable and output directories, optionally generates metabuild glue, and constructs a host-side process with a dense environment: `OUT_DIR`, package metadata, jobs/profile/host/target details, feature flags, cfg-derived `CARGO_CFG_*`, wrappers, encoded rustflags, artifact dependency env vars, and linker information.

It then creates two `Work` closures. The dirty path runs the script, injects dependent build-script metadata as `DEP_*` and optionally `CARGO_DEP_*`, streams stdout/stderr for diagnostics, persists stdout/stderr/root-output files, parses stdout directives via `BuildOutput::parse`, optionally emits machine-readable JSON, and inserts parsed results into `BuildScriptOutputs`. The fresh path reuses prior stdout by reparsing the saved file, translating old/new `OUT_DIR` locations as needed. `BuildOutput::parse` itself recognizes both old `cargo:` and new `cargo::` syntaxes, enforces MSRV rules for new syntax, validates directives, and accumulates cfg/linker/env/rerun/log/metadata state. Separately, `build_map` recursively walks the unit graph, preloads build-script overrides, parses previous explicit deps for `RunCustomBuild` units, and computes the transitive `BuildScripts` information needed to propagate `-L` and plugin runtime search paths.

## Dependencies
- Build execution: `BuildRunner`, `Job`, `Work`, `fingerprint`, `JobState`.
- Compiler/build-graph types: `Unit`, `CompileMode`, `UnitHash`, `Target`, `PackageId`, `ProfileRoot`.
- Artifact/runtime helpers: `artifact::get_env`, `get_dynamic_search_path`, `machine_message`.
- Parsing/config types: `cargo_platform::Cfg`, `RustVersion`, `paths`, `anyhow`.

## Integration points
- `build_runner/mod.rs` relies on `build_map` before queue execution and later consumes `build_script_outputs`, `build_explicit_deps`, and `build_scripts`.
- `compilation.rs` later injects build-script env vars into runtime/compiler processes using the metadata IDs produced here.
- Fingerprint logic uses `BuildDeps` and the persisted stdout/root-output files to decide freshness.
- Dynamic library search-path handling for compiler plugins/proc macros depends on the `plugins` set and `LibraryPath` classification.

## Risks
- The stdout protocol is effectively an ABI between Cargo and build scripts; parsing changes are highly compatibility-sensitive.
- Metadata IDs are the sole key into shared build-script state, so collisions or mismatches would corrupt env/link propagation.
- Reusing cached stdout through the fresh path assumes deterministic build-script behavior under unchanged rerun triggers.
- The environment is large and partly synthesized; missing one variable can silently break build scripts or rebuild detection.
- New `cargo::` syntax is MSRV-gated, so syntax handling must stay aligned with Rust release boundaries.

## Test/build signals
- The file contains extensive comments about protocol compatibility, ordering guarantees, and old/new syntax behavior.
- Persisted files `stdout`, `stderr`, and `root-output` are explicit build signals used for freshness and relocation handling.
- JSON emission through `machine_message::BuildScript` shows this code also feeds structured frontend output, not just internal state.
