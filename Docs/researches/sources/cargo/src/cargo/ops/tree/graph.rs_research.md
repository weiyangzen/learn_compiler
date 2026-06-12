# Research: sources/cargo/src/cargo/ops/tree/graph.rs

## Purpose
This file builds and manages the dependency graph used by `cargo tree`. It models both package nodes and optional feature nodes, tracks edge kinds, supports inversion/reachability/duplicate analysis, and encodes target-aware dependency filtering.

## Important APIs/Data Structures
- Graph identity types: `NodeId`, `Node`, `Edge`, `EdgeKind`.
- `Graph<'a>`: owns nodes, adjacency sets, package lookup map, CLI feature markers, and dependency-name mapping used for feature edges.
- `build(...)`: public graph-construction entrypoint.
- Graph transforms/helpers: `edges_of_kind`, `from_reachable`, `invert`, `find_duplicates`, `indexes_from_ids`, `is_cli_feature`.
- Construction helpers: `add_pkg`, `add_feature`, `add_cli_features`, `add_internal_features`, `add_feature_rec`.

## Control Flow
- `build` gathers workspace members matching the requested specs and sorts them for deterministic output.
- For each member and requested compile kind, it calls `add_pkg`.
- `add_pkg` memoizes package nodes by `(PackageId, activated features, compile kind)`, then walks resolved dependencies.
- Dependency edges are filtered by target activation, selected dependency kinds, proc-macro exclusion, public-only mode, and optional-dependency activation in the resolved feature set.
- In non-feature mode, package nodes connect directly to dependency package nodes.
- In `graph_features` mode, dependency features and default-feature activation are represented as intermediate feature nodes, and a `dep_name_map` is built for later `dep/feat` resolution.
- `add_cli_features` injects root feature nodes representing command-line requests.
- `add_internal_features` recursively follows `[features]` definitions so feature-to-feature and feature-to-dependency-feature relationships become explicit graph edges.
- The graph layer also supports inversion for `--invert`, duplicate detection for `-d`, and subgraph extraction from reachable roots.

## Dependencies
- Uses `Resolve`, `ResolvedFeatures`, `CliFeatures`, `RustcTargetData`, and package metadata from Cargo core.
- Depends on `TreeOptions` for filtering policy and target/public/proc-macro settings.

## Integration Points
- Produced by `tree::mod::build_and_print` and later consumed by the formatter/printer.
- The feature-node model is what enables `cargo tree -e features` style displays and CLI-feature inversion output.
- Uses package identity plus compile kind, so host/target duplicates are representable separately.

## Risks
- The graph’s semantics are tightly coupled to resolver feature activation rules and unit-dependency target filtering; drift from build planning logic would make `cargo tree` misleading.
- `graph_features` fundamentally changes node identity and disables some assumptions such as duplicate detection over `dep_name_map`.
- Recursive feature expansion must avoid cycles; this is handled by checking whether feature edges already existed before recurring.

## Test/Build Signals
- Deterministic sorting in node and edge construction is a strong signal that the file is designed for stable output and snapshot testing.
- Good regression targets include public-only filtering, proc-macro exclusion, target filtering, duplicate detection, inversion, and feature-edge recursion.
