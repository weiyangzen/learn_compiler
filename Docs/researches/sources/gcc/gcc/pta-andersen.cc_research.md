# Research: sources/gcc/gcc/pta-andersen.cc

## Purpose
This file implements GCC's Andersen-style solver for tree-based points-to analysis. It transforms the global constraint vector into a graph, performs offline variable substitution and equivalence compression, detects indirect cycles, and then runs a worklist-style propagation solver to compute final points-to sets and representative nodes.

## Important APIs/Data Structures
- `constraint_graph`: central mutable solver state. It stores graph size, successor and predecessor bitmaps, implicit predecessor edges, union-find representatives, pointer/location equivalence labels, points-to bitmaps, direct-node markers, address-taken markers, and per-node complex constraints.
- `find`, `unite`, `union_find_compress_all`: union-find helpers for node representatives.
- `scc_info`: SCC traversal state with visited/deleted bitmaps, DFS numbering, node remapping, and SCC stack.
- `solve_constraints()`: exported entry point in namespace `pointer_analysis`; orchestrates the full pipeline.
- `build_pred_graph()`, `build_succ_graph()`: materialize predecessor-side and successor-side graph views from the global `constraints` vector.
- `perform_var_substitution()`, `rewrite_constraints()`, `unite_pointer_equivalences()`: offline optimization passes that collapse equivalent nodes and discard non-pointer constraints.
- `solve_graph()`: iterative propagation engine for complex constraints and copy edges.
- `do_sd_constraint()`, `do_ds_constraint()`, `do_complex_constraint()`: handlers for dereference-sensitive constraints and offset-aware transfers.

## Control Flow
`solve_constraints()` first reorders `varmap` so non-pointed-to variables drift toward the end of bitmaps, then rewrites all stored constraints to the new IDs. It initializes a graph at twice the var count to reserve fake REF nodes, builds predecessor information, performs SCC-based condensation and pointer/location equivalence labeling, rewrites constraints to representative nodes, rebuilds the successor graph, moves complex constraints onto owning nodes, unites pointer-equivalent nodes, detects indirect cycles, removes predecessor/fake-node scaffolding, and finally runs `solve_graph()`.

`solve_graph()` maintains a `changed` bitmap of representative nodes with new solution bits. Each iteration recomputes a topological order, optionally collapses indirect cycles, computes per-node deltas against `oldsolution`, re-normalizes complex constraints after unifications, applies dereference/offset transfer functions, and propagates newly discovered bits along successor edges. The solver terminates when no node changes.

## Dependencies
- Includes `tree-ssa-structalias.h` for global pointer-analysis state such as `constraints`, `varmap`, `varinfo_t`, special IDs, statistics, and dumping helpers.
- Uses GCC bitmap, sbitmap, `auto_vec`, hash-table, and obstack infrastructure for compact graph storage and iteration.
- Depends on dump infrastructure (`dump_file`, `dump_flags`) for graph and detail traces.
- Uses special global vars such as `anything_id`, `escaped_id`, `storedanything_id`, and `var_rep`.

## Integration Points
- `pta-andersen.h` exposes only `solve_constraints()`, making this file the implementation body behind that narrow public API.
- The solver consumes the global constraint IR produced elsewhere and writes back results into `varinfo->solution` bitmaps plus the final `var_rep` representative map.
- Debug support is integrated through `dump_constraint_graph`, `dump_pred_graph`, and `debug_constraint_graph()`, which emit DOT-format graph views for GCC dumps.

## Risks
- The file relies on many mutable global structures and bitmap obstacks; incorrect lifecycle ordering could leak memory or retain stale state across phases.
- Unification mutates constraints in place and re-sorts complex vectors during solving; bugs here could silently duplicate, drop, or misorder constraints.
- Offset handling intentionally expands to overlapping fields or full subfield sets for unknown offsets, so mistakes tend to become unsound precision losses rather than obvious crashes.
- Special handling for `ANYTHING`, `ESCAPED`, and fake REF nodes is heuristic-heavy; edge-pruning and indirect-cycle collapsing can alter propagation in hard-to-debug ways.

## Test/Build Signals
- The file has no local selftests, so confidence comes from successful integration into GCC's pointer-analysis passes and dump-based inspection.
- Rich `TDF_DETAILS` and `TDF_GRAPH` dump hooks are a strong debugging signal for validating graph shape, substitutions, and solve iterations.
- The implementation is large and template/macro heavy; successful compilation depends on the surrounding GCC pointer-analysis infrastructure and bitmap APIs remaining stable.
