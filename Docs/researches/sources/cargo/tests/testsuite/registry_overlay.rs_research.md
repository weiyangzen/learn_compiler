# Research: sources/cargo/tests/testsuite/registry_overlay.rs

## Purpose
This file tests Cargo's registry overlay mechanism, where one registry index is layered on top of another so that local or alternate index entries can supplement or supersede the base registry. The cases focus on resolution precedence, mixed dependency graphs across overlay and base registries, and the ability to overlay non-default registries as well as crates.io.

## Important APIs/data structures
- `setup()` is the shared fixture constructor. It builds an alternate registry and a base HTTP index registry, then returns `(TestRegistry, String)` where the string is the local filesystem path to the overlay index.
- `overlay_registry(&reg.index_url(), &alt_path)` on the command builder is the key harness API under test. Every case drives Cargo through this overlay entry point.
- `Package` publishes crates either to the base registry or to the alternate/local overlay via `.alternative(true)` and `.local(true)`.
- `str![[...]]` plus `with_stderr_data(...)` are used in the precedence-focused tests to distinguish whether Cargo downloaded from the HTTP index or unpacked directly from the local overlay path.

## Control flow
- `overlay_hit()` establishes the simplest case: the requested crate exists only in the local overlay, so `cargo check` must still succeed when the overlay is configured.
- `registry_version_wins()`, `overlay_version_wins()`, and `version_precedence()` form the precedence matrix. They publish different versions, or the same version, to base and overlay registries and assert which source wins based on Cargo's overlay rules.
- `local_depends_on_old_registry_package()` and `registry_dep_depends_on_new_local_package()` extend the overlay mechanism into transitive resolution, proving the solver can cross from local overlay crates to older base-registry crates and vice versa.
- `alt_registry()` verifies that overlaying is not restricted to the built-in crates.io path by treating an alternate registry as the base and reusing the dummy default registry as the overlay path.

## Dependencies
- Internal harness dependency: `crate::prelude::*`.
- Registry fixtures: `Package`, `RegistryBuilder`, and `TestRegistry`.
- Project builder: `project()`.
- Output assertion support: `cargo_test_support::str`.
- The file depends on the registry test harness being able to expose an index URL as a local path string, which is then passed back into Cargo as the overlay source.

## Integration points
- Exercises overlay-aware source resolution in Cargo's registry subsystem.
- Exercises precedence rules between HTTP sparse index data and local overlay data when both can satisfy the same dependency.
- Exercises transitive dependency resolution when part of the graph resolves from the overlay and part from the underlying registry.
- Exercises alternate-registry configuration, not just the default crates.io replacement path.

## Risks
- The semantics around which source wins when both provide the same version are subtle; this file codifies that local overlay entries can still win even when the version is equal, so changes here can have surprising downstream effects.
- Because the tests distinguish `[DOWNLOADED]` from `[UNPACKING]`, logging or source labeling changes may look like functional regressions even when the chosen package identity is unchanged.
- The file is small, so each test covers a broad rule. If overlay behavior changes, there is little helper abstraction to isolate the breakage by subsystem.

## Test/build signals
- Success is primarily `cargo check` completing under different overlay graphs.
- Precedence signals come from stderr snapshots showing whether the chosen crate came from the HTTP registry or the local overlay path.
- Transitive-graph signals come from mixed graphs resolving successfully without extra special casing in the test code, demonstrating integration with Cargo's normal resolver and fetch pipeline.
