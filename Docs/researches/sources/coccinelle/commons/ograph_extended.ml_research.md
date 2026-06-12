# Research: sources/coccinelle/commons/ograph_extended.ml

## Purpose
`ograph_extended.ml` provides a functor-generated graph library with both persistent and mutable object-oriented graph implementations. It targets cases where nodes need stable integer identities distinct from node payload values, and it also includes DFS traversal and Graphviz export helpers.

## Important APIs/data structures
- Functor `Make` parameterized by ordered/set/map modules for keys and edges.
- Exposed classes:
  - persistent `['node] ograph_extended`;
  - mutable `['node] ograph_mutable`.
- Core storage:
  - `nods : key -> node`;
  - `succ : key -> set of (dst_key, edge)`;
  - `pred : key -> set of (src_key, edge)`;
  - `free_index` for auto-assigned integer keys.
- Traversal/export APIs: `dfs_iter`, `dfs_iter_with_path`, `print_ograph_*`, `print_ograph_mutable_generic`.

## Control flow
- Persistent class methods return updated object copies using OCaml object update syntax (`{< ... >}`); mutable methods edit in place.
- `add_node` auto-allocates `free_index`, initializes empty predecessor/successor sets, and advances the counter.
- `add_nodei` allows caller-supplied keys and still bumps `free_index` past the max seen key.
- Arc updates modify both `succ` and `pred`. The mutable version explicitly rolls back `succ` if adding/removing the reverse index fails, preserving bidirectional consistency better than the persistent version.
- `dfs_iter` performs a set-driven depth-first traversal with a `Hashtbl` of visited keys; `dfs_iter_with_path` threads the path prefix into the callback.
- Graphviz generation walks `nodes`, renders labels/colors, then emits edges from `successors`. Optional launching shells out to `dot` and `gv`.

## Dependencies
- Requires functor arguments implementing `Set.OrderedType`, `Set.S`, and `Map.S`.
- Depends on `Common.with_open_outfile`, `Common.filename`, and `Common.spf`.
- Launch support depends on external `dot` and `gv` executables plus `Unix.system`.

## Integration points
- Suitable for analyses where duplicate payloads must exist as distinct nodes, such as repeated syntax occurrences.
- Printer functions integrate with graph debugging/visualization workflows elsewhere in Coccinelle.
- The generic printer accepts a node-rendering callback, enabling domain-specific color and label policies.

## Risks
- `del_node` removes node tables but does not purge incoming/outgoing arcs from neighboring adjacency sets, so dangling references are possible unless callers clean arcs first.
- `KeyMap.find` failures surface directly as `Not_found`, so callers must ensure node existence before arc operations.
- Persistent and mutable variants are similar but not identical; rollback logic exists only in the mutable implementation.
- DFS uses recursion and may overflow on very deep graphs.
- Visualization helpers rely on external Unix tooling and shell command success.

## Test/build signals
- No inline tests in this file.
- The design comments document intended invariants and performance concerns, signaling that correctness depends on maintaining predecessor/successor completeness.
- The functorized structure suggests this module is built as reusable infrastructure rather than a one-off graph implementation.
