# Research: sources/cargo/src/cargo/util/toml/targets.rs

## Purpose
This module implements Cargo's target-discovery and target-normalization rules. It merges explicit `Cargo.toml` target declarations with conventional filesystem layout such as `src/lib.rs`, `src/main.rs`, `examples/*.rs`, `tests/*.rs`, and `benches/*.rs`, then converts the result into Cargo core `Target` values.

## Important APIs/Data Structures
- `to_targets(...) -> CargoResult<Vec<Target>>`: package-level entrypoint that assembles lib, bins, examples, tests, benches, and build-script targets.
- `normalize_lib`, `normalize_bins`, `normalize_examples`, `normalize_tests`, `normalize_benches`: per-target-kind normalization passes.
- `to_lib_target`, `to_bin_targets`, `to_example_targets`, `to_test_targets`, `to_bench_targets`: conversion from normalized TOML targets into runtime `Target` objects.
- `normalize_targets` and `normalize_targets_with_legacy_path`: generic normalization engines reused across target kinds.
- Inference helpers: `inferred_lib`, `inferred_bins`, `infer_from_directory`, `infer_any`, `infer_file`, `infer_subdirectory`.
- Validation helpers: `validate_unique_names`, `validate_unique_build_scripts`, `validate_target_name`, `validate_proc_macro`, `validate_crate_types`, `target_path`.

## Control Flow
`to_targets` starts with an empty vector, optionally adds a library target, then appends binaries, examples, tests, and benches derived from the normalized manifest. It separately processes custom build scripts and metabuild declarations, rejecting invalid combinations such as simultaneous `build` and `metabuild`, missing metabuild packages in `build-dependencies`, or duplicate build-script stems.

Each `normalize_*` path first checks whether TOML is already normalized. If so, it mainly validates names, proc-macro settings, crate types, and normalizes paths. Otherwise it computes inferred targets from the package root, merges explicit and inferred targets in `toml_targets_and_inferred`, decides whether autodiscovery is active, validates the merged set, resolves missing paths with `target_path`, and records warnings or deferred errors when layout expectations are violated.

Autodiscovery logic is edition-sensitive. In Edition 2015, explicit target sections suppress inference unless the user opts in, and the module emits a forward-compatibility warning describing which files would become discovered targets in newer editions. In newer editions, explicit declarations and inferred files are merged unless disabled through the package's `auto*` flags.

## Dependencies
- Manifest schema types from `cargo_util_schemas::manifest`, especially `TomlTarget` and per-kind aliases.
- Cargo core target model: `Target`, `Edition`, `Feature`, `Features`, `CrateType`, `RustdocScrapeExamples`.
- Filesystem/path utilities: `std::fs`, `std::path`, `cargo_util::paths`.
- Local utility hooks: `closest_msg`, `restricted_names`, and `deprecated_underscore`.
- Error handling via `anyhow` and Cargo's `CargoResult`.

## Integration Points
- Invoked from `util::toml::normalize_toml` and `to_real_manifest` to turn manifest declarations into buildable targets.
- Its inferred layout rules define how Cargo interprets conventional project directory structure when `Cargo.toml` omits explicit target metadata.
- The resulting `Target` objects feed compilation, testing, documentation, and packaging pipelines.
- Warning strings from this module propagate into manifest warnings accumulated by the loader.

## Risks
- Target inference is convention-heavy, so seemingly small path or edition changes can create or suppress targets unexpectedly.
- Validation spans many compatibility rules: proc-macro restrictions, crate-type conflicts, duplicate names, and legacy path behavior. Any rule drift can break existing manifests or silently change build graphs.
- `toml_targets_and_inferred` must preserve deterministic ordering; non-determinism would leak into workflows like `cargo vendor`.
- Deferred path errors are collected into a side `errors` sink rather than failing immediately, which makes ordering and aggregation important for understandable diagnostics.

## Test/Build Signals
- The module is instrumented with `#[tracing::instrument]` on high-level normalization/conversion functions, reflecting its importance in manifest processing.
- Comments explicitly call out determinism for `cargo vendor`, showing this file is part of reproducible-output expectations.
- No inline tests are present here; validation depends on Cargo's testsuite covering target inference, edition migration warnings, build-script uniqueness, and per-target configuration semantics.
