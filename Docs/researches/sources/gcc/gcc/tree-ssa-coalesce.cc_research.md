# Research: sources/gcc/gcc/tree-ssa-coalesce.cc

## Purpose
This file implements SSA-name coalescing for GCC tree SSA. Its job is to identify SSA names that should share the same partition so later out-of-SSA lowering or live-range based rewriting can avoid redundant copies. The implementation builds a weighted list of desirable coalesces, computes liveness-derived conflicts, and then merges compatible partitions in a cost-driven order.

## Important APIs and data structures
- `coalesce_ssa_name (var_map)`: exported entry point. It orchestrates coalesce-list construction, live-range analysis, conflict-graph construction, sorting, and partition merging.
- `gimple_can_coalesce_p (tree, tree)`: exported predicate that enforces type, mode, register-vs-stack, promotion, and optimization-policy constraints for coalescing candidates.
- `coalesce_pair`: records a pair of SSA versions plus `cost`, lazy `conflict_count`, and discovery `index` used for sorting.
- `coalesce_list`: owns the hash table of pairs, the sorted array used by the greedy phase, and a separate `cost_one_list` fast path for cheap single-use copies.
- `ssa_conflicts`: bitmap-backed conflict graph for current partitions; conflict rows are merged as partitions merge.
- `live_track`: helper used while building the conflict graph from live-range data.
- `var_map` integration: partition lookups, unions, partition leaders, base-index assignment, and optional `_BitInt` bookkeeping all flow through the passed map.

## Control flow
`coalesce_ssa_name` starts by collecting coalescing opportunities from the selected region with `create_coalesce_list_for_region`. That scan walks PHIs, assignments, returns, and matching inline-asm operands, and records weighted copy opportunities while marking the participating SSA versions in `used_in_copies`.

If the map is in out-of-SSA mode, `populate_coalesce_list_for_outofssa` adds extra mandatory or near-mandatory pairs for default defs, `RESULT_DECL`s, and same-decl names when variable coalescing is disabled. The pass then narrows the partition view to names involved in copies and computes `partition_to_base_index` with `compute_optimized_partition_bases`, grouping tentatively coalescible names into shared base classes before conflict analysis.

The second phase computes liveness and builds the interference graph with `calculate_live_ranges` and `build_ssa_conflict_graph`. Once conflicts exist, `sort_coalesce_list` orders candidate pairs primarily by cost, then by conflict pressure and discovery order. `coalesce_partitions` first forces abnormal-edge PHI coalesces, then greedily pops candidates and calls `attempt_coalesce`, which rejects conflicting pairs and otherwise unions partitions and merges conflict rows. If `_BitInt` handling is enabled, `coalesce_bitint` performs an extra size-aware pass after the main greedy phase.

## Dependencies
- GCC SSA and GIMPLE infrastructure: `tree.h`, `gimple.h`, `ssa.h`, `tree-ssa.h`, `gimple-iterator.h`.
- Liveness and dataflow: `tree-ssa-live.h`, `tree-dfa.h`.
- CFG/profile/cost information: edges, block frequencies, `predict.h`, `dumpfile.h`.
- Partitioning and lowering support exposed through `var_map`, `partition_*`, and out-of-SSA consumers.
- Type/layout helpers: `stor-layout.h`, `gimple-lower-bitint.h`, promotion and compatibility checks.

## Integration points
- Out-of-SSA lowering calls `coalesce_ssa_name` to collapse compatible SSA names before materializing copies.
- The same engine can run in a live-range computation context, using `map->outofssa_p` to decide whether out-of-SSA-specific pairs should be added.
- `gimple_can_coalesce_p` is the contract that keeps this file aligned with partition-base computation and downstream RTL location expectations.
- Debug and dump infrastructure is wired throughout via `dump_file` and `TDF_DETAILS`, which is important for pass diagnostics and regression triage.

## Risks
- The correctness boundary is tight: `gimple_can_coalesce_p`, `compute_optimized_partition_bases`, and actual partition union rules must stay consistent or the pass can create illegal merged lifetimes.
- Abnormal-edge PHI pairs are treated as must-coalesce; failure triggers `internal_error ("SSA corruption")`, so upstream invariants are assumed rather than recovered from.
- The greedy sort uses stale `conflict_count` information after merges, so it intentionally trades optimality for compile-time cost.
- `_BitInt` special casing relaxes type compatibility based on size in some partitions; that is profitable for lowering but increases sensitivity to declaration-kind restrictions.
- Cost heuristics depend on profile and edge shape, so poor profile data can bias merge order away from best copy-elimination outcomes.

## Test/build signals
- The file defines a normal GCC tree pass implementation unit rather than a standalone binary; the main signal is successful compilation into GCC plus stable behavior of the out-of-SSA pipeline.
- Built-in diagnostics include detailed dumps of maps, live info, conflict graphs, sorted pairs, and merge attempts under `TDF_DETAILS`.
- Hard failure paths are explicit: abnormal-edge must-coalesce violations surface as an internal compiler error, which makes this file a likely suspect when SSA corruption appears during out-of-SSA.
