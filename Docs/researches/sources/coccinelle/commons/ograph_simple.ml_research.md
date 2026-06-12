# Research: sources/coccinelle/commons/ograph_simple.ml

## Purpose
`ograph_simple.ml` implements a simpler mutable graph abstraction than `ograph_extended`: callers supply their own node keys, and the module maintains forward and reverse adjacency maps plus a few convenience graph queries and a Graphviz writer.

## Important APIs/data structures
- Functor `Make` parameterized over ordered key/node/edge and set/map modules.
- Single exposed class `ograph_mutable`.
- Internal state:
  - `nods : key -> node`;
  - `succ : key -> set of (dst_key, edge)`;
  - `pred : key -> set of (src_key, edge)`.
- Additional methods beyond the extended variant:
  - `del_leaf_node_and_its_edges`;
  - `ancestors`;
  - `leaf_nodes`.
- Output helper: `print_ograph_generic`.

## Control flow
- `add_node` initializes node payload and empty predecessor/successor entries for the given key.
- `add_arc` and `del_arc` update both adjacency maps symmetrically.
- `del_leaf_node_and_its_edges` first checks `is_leaf_node`; if true, it removes each predecessor arc and then deletes the node.
- `leaf_nodes` folds over `nodes`, collecting keys whose successor sets are empty.
- `ancestors` computes the transitive closure of predecessor keys by repeatedly unioning predecessor sets until a fixpoint is reached.
- `print_ograph_generic` writes a DOT graph by iterating nodes and then each node’s successors.

## Dependencies
- Depends on the functor-supplied `Set`/`Map` implementations.
- Uses `Common.spf` and `Common.with_open_outfile` for DOT generation.

## Integration points
- Fits analyses where node identity already exists externally, eg filenames, strings, or AST identifiers.
- Complements `ograph_extended`: same general adjacency model, but no internal key allocator and a slightly richer graph-query API.
- DOT output supports visualization/debugging from other modules.

## Risks
- As in the extended graph module, plain `del_node` does not clean up adjacency entries in neighboring nodes, so direct use can leave dangling arcs.
- `ancestors` is simple but may be expensive on large dense graphs because it repeatedly folds whole key sets to reach a fixpoint.
- Methods rely on `KeyMap.find` and can raise `Not_found` for missing keys.
- DOT output does not escape key strings itself; correctness depends on caller-supplied `str_of_key`/`str_of_node`.

## Test/build signals
- No inline tests.
- The opening comment explicitly contrasts this module with `ograph_extended`, which is a useful maintenance signal for choosing the right abstraction during builds or refactors.
