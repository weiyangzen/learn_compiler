# Research: sources/cargo/tests/testsuite/artifact_dep.rs

## Purpose
This file is Cargo's primary integration suite for artifact dependencies enabled by `-Z bindeps`. It verifies manifest parsing, target selection, feature resolution, environment-variable exposure, build-script behavior, publishing semantics, fingerprinting, documentation behavior, and transitive dependency isolation for dependencies declared with `artifact = ...`.

## Important APIs/data structures
- `basic_manifest`, `basic_bin_manifest`, `project()`, and `Package`: create local and registry-backed crates that expose bins, libs, cdylibs, staticlibs, and proc-macros in different combinations.
- Cross-compilation helpers from `crate::utils::cross_compile`: `alternate`, `native`, `can_run_on_host`, and `disabled` gate target-sensitive scenarios.
- `RegistryBuilder` and published packages with `.schema_version(3)` or `registry::Dependency::artifact(...)`: used to test registry index support for artifact-aware dependency metadata.
- Environment-variable contracts such as `CARGO_BIN_FILE_*`, `CARGO_BIN_DIR_*`, `CARGO_CDYLIB_FILE_*`, and `CARGO_STATICLIB_FILE_*`: these are central observable outputs of artifact dependency resolution.
- Local helpers `assert_artifact_executable_output(...)` and `build_script_output_string(...)`: inspect generated artifact paths and build-script outputs after Cargo runs.
- `assert_e2e` and `str!`: used for exact output matching and file-content assertions.

## Control flow
The suite begins with manifest-validation failures, proving that invalid artifact specifiers, stray `lib`/`target` keys, and stable-channel usage fail early. It then broadens into execution semantics: feature unification between lib and bin views of the same dependency, feature separation across different targets, target-specific dependency activation, build-script access to generated artifacts, and errors when target annotations are illegal or unresolved. A large middle section tests how artifact dependencies interact with build scripts, doctests, docs, packaging, optional features, renamed dependencies, registry index versioning, proc-macros, and shared/transitive dependency graphs. The later tests focus on rebuild behavior and graph isolation: fingerprint propagation when artifact binaries change, decoupling feature or proc-macro state between normal dependencies and same-target artifact dependencies, and proving that target requirements of an artifact dependency do not incorrectly propagate into its build-script-only or proc-macro-only dependencies. Most tests create a fixture project, run `cargo` with nightly masquerading, then assert stderr, filesystem outputs, or build-script-generated text.

## Dependencies
- `crate::prelude::*` and `cargo_test_support` utilities for project creation, registry publishing, command execution, and output assertions.
- `cargo_test_support::compare::assert_e2e` for normalized output comparisons.
- `cargo_test_support::registry::{Package, RegistryBuilder}` plus `publish`/`registry` helpers for registry-backed artifact dependency tests.
- Cross-compilation support modules and `rustc_host()` for same-target versus alternate-target behavior.
- Standard filesystem reads through `std::fs` inside helper functions that inspect build output.

## Integration points
- Directly exercises Cargo manifest parsing for the unstable `artifact` and `target` dependency keys.
- Connects resolution logic with compiler invocations, target selection, feature unification rules, and build-script environment injection.
- Validates packaging/upload normalization for artifact dependency metadata, including serialized `artifact`, `lib`, and `bindep_target` fields.
- Interacts with `cargo tree`, `cargo doc`, `cargo test`, `cargo publish`, and lockfile/update flows, so the suite spans resolver, compiler orchestration, docs, packaging, and registry-index compatibility.

## Risks
- This file is large and behaviorally dense, so failures can indicate parser, resolver, target, packaging, or build-script regressions; diagnosis is not localized.
- Many assertions are target- and platform-dependent, especially cross-compilation, proc-macro, and executable path-layout checks.
- The suite depends on unstable nightly-only semantics whose manifest shape and environment-variable contracts may evolve.
- Registry-backed tests for schema version 3 and artifact metadata are sensitive to lockfile/index format changes, making them maintenance-heavy.
- Several tests infer correctness from exact stderr ordering or `rustc` command fragments, which can be brittle if command rendering changes without semantic regressions.

## Test/build signals
- Early negative tests expect precise parse or target-information failures and exit status `101`, making them strong parser/resolver guards.
- Positive build/test/doc flows look for `[COMPILING]`, `[CHECKING]`, `[DOCUMENTING]`, `[DOCTEST]`, and `[FINISHED]` markers, often alongside targeted `rustc` command fragments.
- Helper-based signals include build-script output contents, lockfile/update output, artifact path existence, and rebuild dirtiness/freshness messages.
- Publishing tests inspect uploaded manifest normalization and archive contents, proving that artifact dependency metadata survives packaging rather than only in-memory resolution.
