# Research: sources/gcc/gcc/tree-loop-distribution.cc

## Purpose
`tree-loop-distribution.cc` implements GCC's loop distribution pass (`ldist`). It analyzes an innermost loop or a small perfect loop nest, partitions statements based on scalar/control/data dependences, and transforms the loop into multiple loops or builtin calls (`memset`, `memcpy`, `memmove`) when that split is expected to improve vectorization or expose library-call patterns.

## Important APIs and Data Structures
The pass is organized around the `loop_distribution` class. Its persistent working state includes:
- `loop_nest`
- `datarefs_vec`
- `has_nonaddressable_dataref_p`
- `ddrs_table`
- `bb_top_order_index`

Core graph/data structures are:
- `rdg_vertex` and `rdg_edge` for the Reduced Dependence Graph (RDG), where vertices are statements and edges represent flow or control dependences.
- `partition`, which stores a bitmap of statements, reduction status, location, partition kind/type, data references, and optional builtin metadata.
- `builtin_info`, used when a partition can become a library call.
- Partition-graph support types `pg_vdata`, `pg_edata`, and `pg_edge_callback_data` for SCC analysis and alias-check extraction.

Important major methods/functions include:
- `build_rdg`, `create_rdg_vertices`, `rdg_build_partitions`
- `classify_partition`, `classify_builtin_ldst`
- `build_partition_graph`, `merge_dep_scc_partitions`, `break_alias_scc_partitions`, `finalize_partitions`
- `distribute_loop`
- `generate_loops_for_partition`, `generate_memset_builtin`, `generate_memcpy_builtin`, `generate_code_for_partition`, `destroy_loop`
- `version_loop_by_alias_check`
- `loop_distribution::execute`

## Control Flow
The pass-level flow in `loop_distribution::execute(function *fun)` is:
1. Reject trivial functions with no real loops.
2. Compute a basic-block topological order used by data-reference ordering.
3. Walk innermost loops only.
4. Skip loops with multiple exits or, outside pattern mode, loops not worth optimizing for speed.
5. If trip count is unknown, try only builtin-style reduction/pattern conversion.
6. Otherwise extend to a supported perfect loop nest with `prepare_perfect_loop_nest`, find seed stmts, lazily compute control dependences, and call `distribute_loop`.
7. If any loop changed, destroy obsolete loop bodies late, reset scalar-evolution caches, mark virtual operands for renaming, and rebuild loop-closed SSA with `rewrite_into_loop_closed_ssa(..., TODO_update_ssa)`.

Inside `distribute_loop`, the transformation pipeline is:
1. Build the loop nest description and RDG, collecting data references per stmt and rejecting unsupported cases such as RDG build failure or too many data refs.
2. Seed and grow statement partitions from candidate statements.
3. Classify each partition as normal, reduction-bearing, or builtin-convertible.
4. If only pattern distribution is allowed, fuse away non-builtin partitions.
5. Fuse reduction partitions, then apply a simple memory-access similarity heuristic to fuse more partitions.
6. Build a partition dependence graph and collapse SCCs. For single loops with addressable refs, alias-only SCC edges can instead be broken and turned into runtime alias checks.
7. Run `finalize_partitions`, applying a coarse cost model and optional memset fusion.
8. If needed, version the loop with `version_loop_by_alias_check`, using `IFN_LOOP_DIST_ALIAS` so the vectorizer can cancel unprofitable distributed paths.
9. Materialize each remaining partition as either a copied/sliced loop body or a builtin call before the loop. Non-selected stmts are removed or rewritten out of the generated loop copies.
10. Destroy the original loop if all useful behavior moved elsewhere.

## Dependencies
This file depends on much of GCC's loop and SSA middle end: `tree-ssa-loop-manip.h`, `tree-ssa-loop.h`, `cfgloop.h`, scalar evolution, vectorizer hooks, data-reference/dependence analysis, control dependence analysis, `tree-into-ssa.h`, `tree-ssa.h`, GIMPLE iterators, builtin folding, alias/runtime-check creation, and CFG utilities. It also interacts with dominance information, profile probabilities, and internal functions.

## Integration Points
This pass is registered as `pass_loop_distribution`, gated by `flag_tree_loop_distribution` or `flag_tree_loop_distribute_patterns`. It requires `PROP_cfg | PROP_ssa`. Its output feeds later vectorization and library-call optimization stages. The pass also integrates tightly with SSA repair: after cloning, deleting, or versioning loops, it marks virtual operands for renaming and triggers SSA reconstruction. Pattern generation relies on implicit builtin decls and GIMPLE folding, while runtime alias versioning relies on loop versioning support and the vectorizer's treatment of `IFN_LOOP_DIST_ALIAS`.

## Risks
The pass has many profitability and legality edge cases. Alias handling is intentionally conservative and falls back when data references are nonaddressable or loop nests are involved. Statement ordering matters: RDG and partition logic depend on topological/basic-block order and `gimple_uid` bookkeeping, so stale UIDs or mismatched traversal would corrupt mapping. Transformation cleanup is also delicate: generated loop copies must preserve reductions, loop-closed PHIs, virtual operands, and debug info, and destroying the original loop requires correctly rewriting remaining virtual uses. The file contains several comments acknowledging heuristic and temporary behavior, especially around partial memset handling, partition cost modeling, and multi-level nest support.

## Test and Build Signals
`pass_loop_distribution` is a standard GIMPLE pass with explicit gate/execute methods, so build-pipeline integration is clear. The file contains numerous dump hooks (`dump_rdg`, `debug_rdg`, partition dumps, optimization-location messages) and many bailout messages that are useful in compiler dump-based regression tests. The final `checking_verify_loop_structure()` call is a strong structural validation signal, and the explicit SSA repair path indicates that correctness is expected to be validated through loop/SSA/vectorization regression suites rather than local unit tests.
