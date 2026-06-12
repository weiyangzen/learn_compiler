# Research: sources/cargo/src/cargo/core/compiler/unused_deps.rs

## Purpose
This file translates rustc `unused_externs` signals into Cargo’s `unused_dependencies` lint. It builds per-package, per-dependency-kind tracking state during compilation and emits structured diagnostics against manifest entries only when Cargo has enough evidence to avoid false positives.

## Important APIs/data structures
- `UnusedDepState`: top-level accumulator keyed by `PackageId` and `DepKind`.
- `UnusedDepState::new(build_runner)`: discovers root units and build-script build units that can contribute unused-extern data, then records declared externs from unit dependencies.
- `UnusedDepState::record_unused_externs_for_unit(unit, unused_externs)`: intersects unused extern sets across all reporting units for one package/kind.
- `UnusedDepState::emit_unused_warnings(...)`: resolves lint configuration from manifest `[lints.cargo]`, suppresses invalid cases, and prints reports through Cargo’s shell.
- `DependenciesState`: stores tracked externs, expected reporting unit count, seen units, and the intersection of unused extern names.
- `ExternState`: pairs a dependent `Unit` with optional manifest dependency records so diagnostics can map back to TOML.
- `dep_kind_of(unit)`: maps `TargetKind` plus `CompileMode` to `DepKind`.
- `is_transitive_dep(...)`: BFS over the unit graph to avoid warning on direct deps that may only exist to activate features on transitive deps.

## Control flow
`new` walks build roots plus selected build-script build units, filters by `selected_dep_kinds`, and populates `externs` from `BuildRunner::unit_deps`. For each compiled unit, `record_unused_externs_for_unit` appends the unit to `seen_units` and computes the running set intersection of unused extern names. At the end, `emit_unused_warnings` fetches the owning `Package`, reads manifest lint settings, determines the effective `LintLevel`, and iterates each unused extern. It suppresses warnings when the lint is allowed, when dev/normal dependency inheritance makes the warning ambiguous, when some units never reported, when the dependency looks transitive, or when the extern was implicitly injected instead of manifest-declared. For surviving cases it locates the manifest key span, builds a primary diagnostic plus optional removal patch/help text, updates warn/error counters, and prints the report.

## Dependencies
- Internal compiler state: `BuildRunner`, `Unit`, `CompileMode`.
- Core model types: `Dependency`, `Package`, `PackageId`, `DepKind`, `TargetKind`.
- Diagnostics/lints: `LintLevel`, `LintLevelProduct`, `get_key_value_span`, `rel_cwd_manifest_path`, `rules::unused_dependencies::LINT`.
- Terminal reporting: `Group`, `Level`, `Snippet`, `Patch`, `Origin`, `AnnotationKind`.
- Collections/utilities: `IndexMap`, `IndexSet`, `BTreeSet`, `InternedString`.
- Observability: `tracing`.

## Integration points
- Consumes unit graph data from Cargo’s compiler pipeline via `BuildRunner`.
- Reads normalized manifest lint configuration and unstable feature state from `Package::manifest()`.
- Emits user-facing diagnostics through `gctx.shell().print_report`.
- Uses `Dependency::toml_path()` to connect compiler extern names back to manifest table entries.
- Encodes Cargo’s policy boundary between rustc’s low-level extern warnings and Cargo’s higher-level manifest linting.

## Risks
- False-positive avoidance is intentionally conservative; if some units fail before reporting, warnings are dropped entirely.
- `is_transitive_dep` does a graph walk over unit dependencies and may become expensive on large graphs.
- The mapping from unit target/mode to `DepKind` is heuristic; changes in compilation modes or target categories can silently shift lint behavior.
- Diagnostic quality depends on manifest span availability; missing parsed documents degrade to path-only reports.
- Dev-vs-normal dependency suppression logic is subtle and may hide genuine issues when a dependency is shared across contexts.

## Test/build signals
- No local `#[cfg(test)]` module is present in this file.
- The file is instrumented with `tracing::{instrument, trace, debug}`, which is a strong signal it is exercised during real builds and debug sessions.
- Error/warning counts are surfaced to the broader build pipeline via mutable counters passed into `emit_unused_warnings`.
