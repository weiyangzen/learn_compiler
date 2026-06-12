# Research: sources/cargo/src/cargo/core/compiler/unit_dependencies.rs

## Purpose
This file lowers Cargo's package-level resolve graph into a `UnitGraph` suitable for compilation. It decides which targets become units, which profile and compile mode each dependency should use, how build scripts and artifact dependencies are represented, how docs and std units are attached, and how synthetic edges are added to make the build executable.

## Important APIs/data structures
- `State<'a, 'gctx>`: mutable context holding workspace, resolves, features, profiles, target data, interner, scrape units, and the growing `unit_dependencies` map.
- `IsArtifact`: local boolean-like marker used when interning units.
- `build_unit_dependencies(...)`: public entry point.
- Core recursion and lowering helpers: `deps_of_roots`, `deps_of`, `compute_deps`, `compute_deps_custom_build`, `compute_deps_doc`, `calc_artifact_deps`, `artifact_targets_to_unit_deps`, `dep_build_script`, `maybe_lib`, `connect_run_custom_build_deps`.
- Construction helpers: `new_unit_dep`, `new_unit_dep_with_profile`, `check_or_build_mode`.

## Control flow
`build_unit_dependencies` initializes `State`, optionally computes a separate std graph with `calc_deps_of_std`, recursively lowers root units with `deps_of_roots`, validates `links` conflicts, attaches std roots to non-host non-build-script units, and finally augments build-script execution edges via `connect_run_custom_build_deps`. It sorts every dependency list at the end for deterministic output, with an explicit exception to preserve user-defined order among multiple build scripts when that unstable feature is enabled.

`deps_of_roots` selects an initial `UnitFor` based on whether the root is a test, proc macro, plugin, custom build, or normal target. `deps_of` memoizes per-unit results in `state.unit_dependencies` and recursively descends after `compute_deps` returns direct edges.

`compute_deps` handles the common non-doc, non-build-script path. It filters resolve dependencies via `State::deps`, materializes artifact dependencies separately, creates one or two unit edges for proc macros depending on `dual_proc_macros`, records dev-dependency-only edges for later cycle avoidance, attaches the package's own build script run unit, adds same-package library edges for binaries/tests/examples, and injects sibling binaries required by integration tests or benches.

Specialized branches exist for build scripts and docs. `compute_deps_custom_build` returns the build-script compile step plus build-time artifact dependencies, while `compute_deps_doc` builds check/doc dependencies, optionally documents dependencies too, attaches build scripts, and adds docscrape units for top-level docs that require scraped examples.

`connect_run_custom_build_deps` is a second pass over the finished graph. It discovers cases where a package's build-script execution must wait for other `links`-providing build-script executions, while filtering out dev-dependency-induced edges and docscrape-induced cycles.

## Dependencies
- Core compilation types: `Unit`, `CompileKind`, `CompileMode`, `CrateType`, `UnitInterner`, `UnitGraph`, `UnitDep`.
- Resolver/profile infrastructure: `Resolve`, `ResolvedFeatures`, `Profiles`, `UnitFor`, `ForceAllTargets`, `HasDevUnits`, `FeaturesFor`.
- Workspace/package/target/dependency types: `Workspace`, `PackageSet`, `Package`, `Target`, `Dependency`, `Artifact`, `ArtifactKind`, `ArtifactTarget`, `DepKind`.

## Integration points
- Produces the `UnitGraph` consumed by `BuildRunner`, the compiler driver, doc-scrape logic, and unit-graph serialization.
- Calls into `standard_lib` indirectly by accepting prebuilt std roots and std resolve/features.
- Encodes feature resolution decisions into interned `Unit`s, including artifact-target-specific feature selection.
- Uses `links::validate_links` after graph construction and propagates `dep_name` for `CARGO_DEP_*` metadata environments.

## Risks
- This file encodes Cargo's most subtle dependency semantics: host vs target compilation, build overrides, doc-only checks, artifact dependencies, public/private dependency flags, and test-specific panic/profile behavior.
- Memoization uses `Unit` identity without `unit_for` in the key, relying on comments that current distinctions are safe; future feature additions could invalidate that assumption.
- The second-pass `connect_run_custom_build_deps` repairs a graph that was initially incomplete, so reasoning about cycles or missing edges requires understanding both passes.
- Artifact dependency handling can create multiple units from one manifest dependency, especially for split library artifact kinds.

## Test/build signals
- Deterministic sorting of dependency lists is explicit and important for snapshot tests.
- The file contains numerous comments describing known cycle hazards and feature interactions, which indicate likely regression areas.
- `trace!` logging of the full dependency map and panics on std-unit collisions provide strong debugging signals during graph-construction tests.
