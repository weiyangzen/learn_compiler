# Research: sources/gcc/gcc/tree-ssa-tail-merge.cc

## Purpose
`tree-ssa-tail-merge.cc` implements GCC's GIMPLE-level tail merge pass for SSA form, but in this file the practical scope is whole-basic-block merging rather than suffix-level instruction cross-jumping. The file targets blocks that have the same successors and equivalent observable behavior, then rewires predecessors so one representative block survives and duplicates are deleted. The pass is described as part of PRE so it can reuse existing value numbering.

## Important APIs and data structures
`same_succ` is the primary grouping structure. It caches a bitmap of member blocks, a bitmap of successor blocks, per-successor edge flags, an `inverse` bitmap for blocks whose true/false successor sense is swapped, and a precomputed hash. The hash/equality pair let the file bucket blocks by "same successors plus similar statement shape" before doing more expensive equality checks.

`bb_cluster` represents a set of blocks proven equivalent enough to merge. It stores the member blocks, the union of their predecessors, an index into `all_clusters`, and `rep_bb`, the chosen survivor. Representative selection is driven by dependency placement via `BB_DEP_BB`, preferring a block whose required reaching definitions are earlier and therefore safer to reuse.

Per-block scratch state is stored in `aux_bb_info` and accessed through macros such as `BB_SIZE`, `BB_SAME_SUCC`, `BB_CLUSTER`, `BB_VOP_AT_EXIT`, and `BB_DEP_BB`. That state tracks statement count, current same-successor bucket, assigned cluster, a temporary virtual operand state, and the latest dependency-defining block.

Key helper APIs include:
- `tail_merge_valueize` and `gvn_uses_equal` for value-number-based operand comparisons.
- `same_succ_hash` and `same_succ::equal` for hash bucketing and structural equality.
- `gimple_equal_p`, `merge_stmts_p`, `same_phi_alternatives`, and `find_duplicate` for proving two blocks can be merged.
- `replace_block_by` for the actual CFG rewrite and bookkeeping.
- `tail_merge_optimize` as the pass driver.

## Control flow
The pass starts in `tail_merge_optimize`. It optionally re-splits critical edges, ensures dominators exist, initializes the same-successor worklist, and then iterates until the worklist is empty, no clusters are found, no blocks are removed, or `param_max_tail_merge_iterations` is reached.

Worklist construction is split into `init_worklist`, `find_same_succ`, and `find_same_succ_bb`. Each block is bucketed by successor set and edge flags, with the hash also encoding statement shape, call target identity, call arguments, loop identity, and successor-phi dependencies.

Within each worklist entry, `find_clusters` calls `find_clusters_1`, which walks block pairs conservatively. It rejects blocks with non-virtual PHIs, EH predecessors, abnormal predecessors, excessive pairwise comparisons, incompatible dependency placement, or mismatched successor PHI alternatives. For surviving pairs, `find_duplicate` walks both blocks backward, skipping debug and purely local defs, and requires statement-by-statement equivalence under `gimple_equal_p` plus merge safety from `merge_stmts_p`. Successful matches are accumulated into clusters with `set_cluster`.

`apply_clusters` then merges each cluster into its chosen representative. `replace_block_by` redirects all incoming edges from the dead block to the representative, updates virtual PHIs, merges profile data, moves user labels, clears stale range info, marks VDEFs for renaming, removes same-successor membership, and deletes the redundant block.

After any CFG change, the pass frees and recomputes dominators, refreshes same-successor buckets for predecessors of deleted blocks via `update_worklist`, and may later repair debug binds in `update_debug_stmts`. If any blocks were removed, the file finishes by marking virtual operands for renaming.

## Dependencies
This file depends heavily on SSA, GIMPLE, CFG, dominance, and value-numbering utilities. The strongest semantic dependencies visible in the file are:
- SCCVN data through `VN_INFO` and `tail_merge_valueize`.
- Dominance queries through `dominated_by_p` and `nearest_common_dominator_for_set`.
- CFG mutation helpers such as `redirect_edge_and_branch`, `delete_basic_block`, `delete_unreachable_blocks`, and `split_edges_for_insertion`.
- Virtual operand maintenance through `mark_virtual_operand_for_renaming`, `mark_virtual_phi_result_for_renaming`, and `mark_virtual_operands_for_renaming`.
- Debug/range cleanup through `update_debug_stmt` and `reset_flow_sensitive_info_in_bb`.

The pass is intentionally not self-contained; it relies on the wider SSA pipeline to repair renamed virtual state after merging.

## Integration points
The integration contract is centered on `tail_merge_optimize(bool need_crit_edge_split)`, which is the externally visible entry point in this file. Its comments state that the optimization runs as part of PRE rather than as a standalone pass so it can share value numbering.

The pass integrates with predecessor/successor PHI semantics in two places: before merging, `same_phi_alternatives` ensures redirected edges will preserve successor PHI values; after merging, `replace_block_by` adds new virtual PHI args when the representative already has a VOP PHI.

It also integrates with later SSA maintenance by explicitly marking virtual operands for renaming instead of rebuilding SSA locally. That keeps this pass small, but makes correctness dependent on later pipeline stages honoring the rename requests.

## Risks
The file is conservative in several places because incorrect merges would be silent miscompilations. Notable risk areas include:
- Memory state equivalence is only approximated. `find_duplicate` allows VUSE mismatches unless a tracked VUSE escaped into defs, so correctness rests on the file's escape heuristics.
- Dependency safety is summarized as a single `BB_DEP_BB` and common-dominator test. The code comments acknowledge this is conservative and not fully precise.
- The pass does not handle blocks with non-virtual PHIs, abnormal predecessors, or EH predecessor complexity, which limits optimization coverage.
- `same_succ_hash` intentionally compresses structural information, so collisions are expected and correctness falls back to later exact comparisons. Performance can still degrade on hard cases, which is why `param_max_tail_merge_comparisons` and `param_max_tail_merge_iterations` exist.
- Debug info can become invalid after merging; the file compensates with `update_debug_stmts`, but only after recomputing dominators.

## Test/build signals
The clearest build-time signal is that the file exports `tail_merge_optimize` and expects to run inside an SSA-enabled, dominator-aware optimization pipeline. Runtime diagnostics are exposed through `dump_file`/`TDF_DETAILS`, `debug_same_succ`, `debug_cluster`, and collision statistics from `same_succ_htab`.

Optimization gating is controlled by `flag_tree_tail_merge` and the tunables `param_max_tail_merge_iterations` and `param_max_tail_merge_comparisons`. The file also contains explicit references to historical regression behavior in its comments, such as sanitizer location handling and dead-code-related cases, which are strong indicators that regression tests around debug info, PHIs, and exceptional statements are important for this pass.
