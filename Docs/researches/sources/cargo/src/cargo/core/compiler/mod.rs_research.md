# Research: sources/cargo/src/cargo/core/compiler/mod.rs

## Purpose
This file is Cargo's central compiler-driver layer. It ties together build planning and execution after unit graphs already exist: it prepares `rustc` and `rustdoc` command lines, schedules work into the job queue, manages artifact linking and message caching, emits machine-readable build output, and translates compiler stderr/stdout into Cargo's diagnostic and timing streams.

## Important APIs/data structures
- `Executor` and `DefaultExecutor`: abstraction for invoking compiler processes, allowing external interception or forced rebuild policy.
- `compile(...)`: recursive scheduler that registers each `Unit`, prepares fingerprinting, chooses `rustc`, `rustdoc`, custom-build, or fresh replay work, and enqueues jobs.
- `rustc(...)` / `rustdoc(...)`: build `Work` closures that perform the actual invocation plus output post-processing.
- `prepare_rustc(...)` / `prepare_rustdoc(...)`: static command construction before runtime-only dependency data is available.
- `build_base_args(...)`, `build_deps_args(...)`, `extern_args(...)`, `lib_search_paths(...)`: main argument assembly helpers for crate metadata, outputs, dependency lookup, and unstable features.
- `OutputOptions`: tracks message format, cache file creation, and diagnostic counters for replay or live execution.
- `ManifestErrorContext`: copied manifest metadata used to enrich diagnostics after compiler output is parsed.
- `on_stderr_line(...)` / `on_stderr_line_inner(...)`: compiler JSON parser and router for diagnostics, timing events, artifact notifications, and future-incompat reports.

## Control flow
`compile` is the top-level local orchestrator. It deduplicates units with `build_runner.compiled`, optionally acquires fine-grained locks, skips non-compile-time units when requested, prepares fingerprints, selects the correct job shape, and enqueues it. Dirty jobs execute `rustc` or `rustdoc` work followed by `link_targets`; fresh jobs replay cached compiler output and still relink final artifacts.

`rustc` and `rustdoc` both follow the same shape: construct the static command, capture build-script metadata and output locations, create a `Work` closure, inject runtime-only flags or environment, run the process with streaming callbacks, and then translate dep-info or touch timestamps to preserve Cargo's freshness model. `rustc` additionally writes SBOM precursor JSON and manages `.rmeta`/`.rlib` edge cases for pipelining.

Compiler stderr handling is centralized in `on_stderr_line_inner`. It distinguishes plain text from JSON, counts warnings/errors, captures `FutureIncompatReport`, section timing events, artifact notifications such as `.rmeta` production, unused-extern notifications, and either renders diagnostics for human output or forwards compiler JSON as Cargo JSON. Fresh builds reuse the same path via `replay_output_cache`.

## Dependencies
- Internal compiler modules: `build_context`, `build_runner`, `custom_build`, `fingerprint`, `job_queue`, `layout`, `locking`, `lto`, `output_depinfo`, `output_sbom`, `rustdoc`, `timings`, `unit_graph`.
- Cargo core/profile types: `Unit`, `CompileMode`, `CompileKind`, `Target`, `Profile`, `BuildOutput`.
- External/process utilities: `cargo_util::ProcessBuilder`, `paths`, `regex`, `serde_json`, `rustfix`, terminal reporting utilities.
- Machine message and diagnostics layers: `machine_message`, `FutureIncompatReport`, `cargo_util_terminal` renderer types.

## Integration points
- Consumes `BuildRunner` state for outputs, metadata, unit dependencies, fingerprint locations, build-script outputs, SBOM destinations, and jobserver inheritance.
- Feeds `JobQueue` with `Work` units and uses `JobState` callbacks to stream stdout/stderr, timing events, and early `.rmeta` completion.
- Invokes `output_depinfo` and `build_sbom` through helper paths in the runtime closures.
- Uses `rustdoc::add_root_urls` and `rustdoc::add_output_format` for documentation-specific command shaping.
- Emits Cargo JSON artifacts and compiler messages for downstream tools and frontends.

## Risks
- The file is a high-complexity flag combinator. Interactions among unstable flags, profiles, output layouts, doc scraping, fine-grained locking, and build-script metadata are easy to regress.
- Correctness depends on exact timestamp handling for dep-info and `.rmeta`; comments already document specific stale-build hazards around incremental compilation.
- Diagnostic parsing assumes one JSON message per line and special-cases certain rustc payloads; compiler output schema changes can silently break timing or lint capture.
- `extern_args` and `build_deps_args` encode subtle pipelining behavior around `.rmeta` versus linkable outputs, especially with `-Zembed-metadata=no`.
- Error suppression for doc-scrape prerequisite failures intentionally hides diagnostics in non-verbose mode, which can obscure real root causes.

## Test/build signals
- Numerous `debug_assert!` and `assert!` calls encode expected invariants around output counters, scrape units, and job state.
- The file emits concrete build artifacts and side effects: linked outputs, message cache files, translated dep-info, SBOM JSON, and Cargo JSON machine messages.
- Many branches are gated by CLI unstable flags such as `binary_dep_depinfo`, `checksum_freshness`, `no_embed_metadata`, `rustdoc_depinfo`, `section_timings`, and `public_dependency`, which are key build-coverage dimensions.
- Logging via `debug!`, `trace!`, and warnings around path filtering, registry mappings, and process output provides observable signals during integration testing.
