# Research: sources/cargo/src/cargo/ops/tree/mod.rs

## Purpose
This file implements the `cargo tree` command front-end. It translates CLI options into resolver inputs, builds the dependency graph, optionally transforms that graph for inversion or duplicate reporting, and prints the final tree with prefix styling and pruning rules.

## Important APIs/Data Structures
- `TreeOptions`: full option bundle for packages, targets, edge kinds, inversion, pruning, deduping, formatting, feature graphing, depth, proc-macro exclusion, and public-only mode.
- `Target`, `Prefix`, `DisplayDepth`: local enums for CLI option semantics.
- `build_and_print(ws, opts)`: public entrypoint.
- Printing helpers: `print`, `print_node`, `print_dependencies`, `edge_line_color`.
- `Pattern` from `format` and `Graph` from `graph` are the main collaborators.

## Control Flow
- `build_and_print` converts target CLI strings into `CompileKind` values and initializes `RustcTargetData`.
- It resolves package specs and decides whether dev-dependencies and all-target behavior are needed from the requested edge kinds and target mode.
- It calls `ops::resolve_ws_with_opts` to obtain a resolved graph plus resolved features.
- For each spec/feature grouping returned by the resolver, it builds a tree graph, computes root specs, and optionally replaces them with `--invert` specs.
- If `--duplicates` is active, it first narrows the graph to the reachable subgraph and then selects duplicate nodes as roots.
- It then inverts the graph when `--invert` or duplicates mode requires it.
- It parses prune specs, warns if no roots remain, or prints each root.
- Printing recursively walks edges in normal/build/dev/feature order, tracks already-printed nodes for deduplication, tracks the current stack for cycle detection, and enforces depth or workspace-only filtering.

## Dependencies
- Uses resolver and target-data machinery from Cargo core.
- Uses sibling `graph` and `format` modules for structure and line rendering.
- Uses style constants and shell output helpers for tree drawing.

## Integration Points
- This file is the UX bridge between dependency resolution and tree rendering.
- It depends on `resolve_ws_with_opts` returning `specs_and_features` groups, which matters for feature-unification modes.
- `print_node` and `print_dependencies` consume the graph in a way that respects both deduplication and cycle reporting.

## Risks
- The command’s output semantics vary significantly with options like `--invert`, `-d`, `--target all`, `--depth workspace`, and `-e features`; option interaction bugs are more likely than isolated-path bugs.
- Deduplication and cycle detection are stateful per print traversal, so subtle changes in visit order can alter output.
- The warning for empty roots hints that target filtering can hide dependencies, which is an expected but potentially confusing behavior edge.

## Test/Build Signals
- The file is well-suited to golden-output tests over combinations of prefix styles, dedupe mode, invert mode, depth settings, and feature edges.
- Runtime observability includes explicit warnings for “nothing to print” and the visible `(*)` markers for repeated or cyclic nodes.
