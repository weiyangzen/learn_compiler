# Research: sources/cargo/src/cargo/ops/cargo_output_metadata.rs

## Purpose
Implements the `cargo metadata` operation. It serializes workspace packages, membership information, target/build directories, workspace metadata, and optionally a fully resolved dependency graph into a stable JSON-oriented structure.

## Important APIs/Data Structures
- `OutputMetadataOptions` captures feature flags, dependency inclusion, metadata schema version, and platform filters.
- `ExportInfo` is the top-level serialized result.
- `MetadataResolve`, `MetadataResolveNode`, `Dep`, and `DepKindInfo` encode the resolved graph, including dependency kinds, target filters, and unstable artifact-dependency fields.
- `build_resolve_graph` and `build_resolve_graph_r` form the graph-construction core.

## Control Flow
`output_metadata` first enforces the supported metadata version. With `no_deps`, it serializes workspace members only; otherwise it calls `build_resolve_graph`, which resolves the workspace with `ops::resolve_ws_with_opts`, builds a `PackageId -> Package` map, and recursively walks dependency edges from workspace members.

`build_resolve_graph_r` normalizes package identifiers, inspects the resolver’s dependency edges, filters/annotates dependency kinds against targets and artifact requirements, emits `MetadataResolveNode` entries, and recurses into reachable dependencies. The result is paired with serialized packages whose IDs appear in the node map.

## Dependencies
- Resolver/compiler subsystems: `Resolve`, `CliFeatures`, `RustcTargetData`, `CompileKind`, `match_artifacts_kind_with_targets`.
- Workspace/package model: `Workspace`, `Package`, `PackageId`, `PackageIdSpec`, `SerializedPackage`.
- Platform and serialization crates: `cargo_platform::Platform`, `serde`.

## Integration Points
- Feeds off the same resolution logic used by build commands, so metadata reflects actual Cargo dependency resolution semantics.
- Exposes target/build directory paths and root package identity to downstream tooling.
- Includes unstable artifact-dependency information, which external tools may use when `-Z bindeps` is active.

## Risks
- The fallback behavior for empty `--filter-platform` intentionally ignores build-target config and resolves “host only”; callers can misinterpret that as full multi-target resolution.
- ID normalization exists to paper over equivalent git source forms, so correctness depends on Cargo’s internal normalization strategy remaining aligned with external expectations.
- Artifact-dependency reporting is conditionally populated and partly unstable, making consumers sensitive to Cargo feature evolution.

## Test/Build Signals
The file is serialization-heavy and has no inline tests. Its strongest build signal is successful workspace resolution through `resolve_ws_with_opts`; parse or resolution errors surface before serialization, and unsupported metadata versions fail immediately.
