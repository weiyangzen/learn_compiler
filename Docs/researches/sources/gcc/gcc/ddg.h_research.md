# Research: sources/gcc/gcc/ddg.h

## Purpose
`ddg.h` defines the public interface and core data structures for GCC's RTL Data Dependence Graph. It makes the graph, edge, and SCC representations available to scheduling code while keeping construction logic in `ddg.cc`.

## Important APIs/data structures
- Opaque-pointer typedefs: `ddg_ptr`, `ddg_node_ptr`, `ddg_edge_ptr`, `ddg_scc_ptr`, `ddg_all_sccs_ptr`.
- Enums:
  - `dep_type` with `TRUE_DEP`, `OUTPUT_DEP`, `ANTI_DEP`.
  - `dep_data_type` with register/memory variants.
- `struct ddg_node`: instruction node with cuid, attached `rtx_insn`, note anchor, in/out edge lists, successor/predecessor bitmaps, `max_dist`, and generic `aux`.
- `struct ddg_edge`: directed dependence with kind, latency, distance, and linked-list hooks.
- `struct ddg`: whole-graph container for a single basic block, including node array, closing branch, load/store stats, and backarcs.
- `struct ddg_scc` and `struct ddg_all_sccs`: SCC storage and recurrence metadata.
- Public functions: graph create/free, dump helpers, SCC create/free, path queries, and `autoinc_var_is_used_p`.

## Control flow
The header mainly establishes type layout and function contracts. The most consequential structural rule is that node `cuid`s are dense and ordered like the basic block's instruction stream, which allows bitmaps and arrays to index directly by node position. Macros `NODE_SUCCESSORS` and `NODE_PREDECESSORS` expose read-only access to node adjacency bitmaps for higher-level algorithms.

## Dependencies
- Depends on GCC RTL types such as `rtx_insn`, `basic_block`, and `sbitmap`, supplied by includers.
- Implementations live in `ddg.cc`.

## Integration points
- Scheduling algorithms can construct DDGs, inspect dependences, compute SCCs, and ask graph reachability questions through this API.
- The structures are tightly coupled to DF/scheduler analyses even though those dependencies are not included directly here.

## Risks
- The API exposes internal structs rather than opaque classes, so field layout is part of the de facto contract and changes ripple outward.
- Successor/predecessor bitmap macros allow direct access; callers are warned not to mutate them casually.
- Several fields (`aux`, `max_dist`) are multipurpose or temporary, so misuse by external algorithms could clash with implementation assumptions.

## Test/build signals
- Build-time consistency depends on struct definitions matching `ddg.cc`.
- Runtime checking is mostly in the implementation through assertions when graphs and SCCs are constructed.
