# Research: sources/cargo/tests/testsuite/features2.rs

## Purpose
This file is the main regression suite for Cargo's newer resolver behavior, centered on `resolver = "2"` and adjacent resolver-version rules. It tests decoupling of normal, build, dev, proc-macro, and inactive-target dependency feature sets; manifest-level resolver configuration; edition-driven defaults; package/install/doc/tree/package behavior under resolver v2; and several non-determinism or panic regressions.

## Important APIs/data structures
- `switch_to_resolver_2(p: &Project)`: A local helper that rewrites a fixture manifest to add `resolver = "2"` under `[workspace]` or `[package]`. Many tests compare pre-v2 and post-v2 behavior by invoking this helper mid-test.
- `project()` and `Package::new(...).publish()` build local and registry-backed graphs with crafted feature combinations.
- `Dependency` helpers such as `.target(...)`, `.enable_features(...)`, `.optional(true)`, `.dev()`, and feature/build/proc-macro helpers model nuanced dependency kinds.
- `p.cargo(...)` executes `check`, `run`, `test`, `tree`, `doc`, `package`, and `install` flows.
- `validate_crate_contents(...)`, `paths::cargo_home()`, filesystem cleanup helpers, and `File::open(...)` support package/archive validation and cache-reset scenarios.

## Control flow
The file begins by defining `switch_to_resolver_2`, then uses a repeated pattern: establish a dependency graph that behaves one way under old unification rules, run a command to show that legacy behavior, mutate the manifest to resolver v2, and rerun to confirm decoupling or changed feature activation. This pattern appears in tests like `inactivate_targets`, `inactive_target_optional`, `decouple_host_deps`, `decouple_dev_deps`, `build_script_runtime_features`, `cyclical_dev_dep`, and `all_feature_opts`.

The next major group covers resolver configuration semantics. Tests such as `resolver_bad_setting`, `resolver_original`, `resolver_not_both`, `resolver_ws_member`, `edition_2021_workspace_member`, `resolver_ws_root_and_member`, and `edition_2021_default_2` verify accepted values, invalid combinations, workspace-root precedence, edition warnings, and edition-2021 defaulting.

The file also contains command-specific regressions. `install_resolve_behavior`, `package_includes_resolve_behavior`, `tree_all`, `doc_optional`, `doc_proc_macro`, and `minimal_download` ensure that non-build commands still respect resolver-v2 distinctions. `minimal_download` is especially broad: it enumerates host/build/dev/inactive-target permutations and uses downloads plus command output to prove that Cargo fetches only the minimally necessary dependency subset for a given command mode.

The later tests focus on correctness under complex graphs: workspace proc-macros, shared dependencies that must be compiled in multiple unit contexts, integration tests with proc-macro/shared crates, optional host dependencies, and a regression preventing proc-macro examples from a dependency from being spuriously unified into the parent package's build.

## Dependencies
- Internal harness imports: `crate::prelude::*`, `crate::utils::cargo_process`, and `crate::utils::cross_compile::disabled`.
- `cargo_test_support::{Project, basic_manifest, project, rustc_host, str}` and `cargo_test_support::cross_compile::alternate`.
- `cargo_test_support::registry::{Dependency, Package}` for dependency graph construction.
- `cargo_test_support::publish::validate_crate_contents` and `cargo_test_support::paths` for archive and cache assertions.
- Standard library `std::fs::File` for reading generated crate archives.

## Integration points
- Directly targets Cargo's resolver implementation for dependency kind partitioning: normal, build, dev, proc-macro/host, and inactive target edges.
- Covers command planners and unit-graph builders for `check`, `run`, `test`, `tree`, `doc`, `package`, and `install`.
- Validates manifest rewriting during packaging and metadata propagation of `resolver = "2"`.
- Interacts with workspace package selection, `--target`, `--profile=test`, doctests, integration tests, and cross-compilation paths.
- Serves as an upstream dependency for `features_namespaced.rs` through `switch_to_resolver_2`.

## Risks
- The file locks in many subtle behavioral distinctions that are easy to regress when changing unit graph construction or feature resolution internals.
- Several tests intentionally compare old and new behavior in one function; if fixture mutation or cache state is mishandled, failures may be misleading.
- `minimal_download`, proc-macro/doc tests, and nondeterminism regressions are high-value but potentially brittle because they depend on precise command planning, parallelism, and cache cleanup.
- Some tests acknowledge existing Cargo quirks, such as stale docs or `cargo tree` downloading more than it strictly needs. Those comments indicate areas where the expected behavior is pragmatic rather than ideal.

## Test/build signals
- Semantic correctness is often expressed through compile-time `compile_error!`, const-eval feature checks, or runtime assertions inside binaries/tests/build scripts.
- Many tests compare old-vs-new resolver outcomes using different expected stdout/stderr or changed environment-derived values.
- Packaging tests inspect generated `.crate` contents to ensure normalized manifests preserve resolver information.
- Download-sensitive tests use exact `[DOWNLOADED]`, `[COMPILING]`, `[CHECKING]`, `[DOCUMENTING]`, and `[FRESH]` traces to prove command-specific dependency selection and caching.
