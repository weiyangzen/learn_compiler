# Research: sources/cargo/src/cargo/core/compiler/output_sbom.rs

## Purpose
This file builds Cargo's SBOM precursor structure for a root `Unit`. The result is serialized elsewhere into JSON files that external tooling can convert into a full software bill of materials.

## Important APIs/data structures
- `Sbom`, `SbomCrate`, `SbomDependency`, `SbomRustc`, `SbomFormatVersion`, `SbomIndex`.
- `SbomDependencyType`: distinguishes normal linked dependencies from build-time-only dependencies.
- `build_sbom(...)`: public constructor for the final graph-backed SBOM structure.
- `build_sbom_graph(...)`: internal traversal that collects all transitive dependency edges.

## Control flow
`build_sbom` snapshots rustc metadata from `BuildRunner`, computes a dependency graph with `build_sbom_graph`, assigns stable indices to every visited `Unit`, converts each node into an `SbomCrate`, and records dependency edges by index. The root unit's compile kind determines the final target triple string embedded in the SBOM.

`build_sbom_graph` performs a graph walk starting from `(root, root, false)`. When it encounters `RunCustomBuild` units, it does not add them as first-class nodes; instead it keeps propagating traversal while marking downstream edges as build dependencies. For normal units it inserts edges into a `BTreeMap<&Unit, BTreeSet<(&Unit, SbomDependencyType)>>`, using proc-macro or inherited build-dependency status to classify the edge kind.

## Dependencies
- `BuildRunner`, `Unit`, `CompileMode`, and `CompileKind`.
- Package/target metadata types such as `TargetKind`, `PackageIdSpec`, and feature strings.
- `Rustc` metadata for compiler version, host triple, wrappers, and verbose version.

## Integration points
- Called from the main compiler driver before `rustc` execution so JSON precursor files can be written next to primary artifacts.
- Reuses the already-built unit dependency graph through `build_runner.unit_deps`.
- The root target string and rustc metadata make the output suitable for downstream provenance or SBOM tooling.

## Risks
- Collapsing `RunCustomBuild` nodes into parent build edges is intentional, but downstream consumers expecting executable build-script nodes will not see them.
- Units can appear multiple times under different settings because the graph is keyed by `Unit`, not package ID alone; downstream tools must not assume one node per crate version.
- Graph traversal uses a visited set keyed by `Unit`; if there are multiple meaningful paths with different inherited build contexts, classification depends on the first visit shape.

## Test/build signals
- Serialization derives on all SBOM structs make schema output straightforward to snapshot test.
- `tracing::trace!` messages announce graph construction and edge insertion.
- Version is hardcoded as `SbomFormatVersion(1)`, giving a stable build-time compatibility signal.
