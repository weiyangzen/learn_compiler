# Research: sources/gcc/gcc/tree-cfgcleanup.cc

## Purpose
`tree-cfgcleanup.cc` implements GCC's main GIMPLE CFG cleanup logic. It removes dead edges and blocks, canonicalizes simple control expressions, merges forwarders and adjacent blocks, repairs loop metadata, offers a PHI-forwarder simplification pass, and provides a late post-optimization CFG cleanup pass before RTL expansion.

## Important APIs/data structures
- Global state: `bitmap cfgcleanup_altered_bbs` tracks blocks with changed terminators/preds/succs/newly-created status.
- Control simplifiers: `remove_fallthru_edge`, `convert_single_case_switch`, `canonicalize_bool_cond`, `cleanup_control_expr_graph`, `cleanup_call_ctrl_altering_flag`, `cleanup_control_flow_bb`.
- PHI/forwarder logic: `phi_alternatives_equal`, `move_debug_stmts_from_forwarder`, `maybe_remove_forwarder_block`, `want_merge_blocks_p`, `cleanup_tree_cfg_bb`.
- Noreturn and abnormal-edge helpers: `fixup_noreturn_call`, `maybe_dead_abnormal_edge_p`, `builtin_setjmp_setup_bb`.
- Traversal/drivers: `cleanup_control_flow_pre`, `cleanup_tree_cfg_noloop`, `repair_loop_structures`, `cleanup_tree_cfg`.
- Passes: `pass_merge_phi`, `pass_cleanup_cfg_post_optimizing`.
- Callgraph integration: `delete_unreachable_blocks_update_callgraph`.

## Control flow
`cleanup_tree_cfg` is the exported entry point. It first runs `cleanup_tree_cfg_noloop`, then repairs loop structures if cleanup marked `LOOPS_NEED_FIXUP`.

Inside `cleanup_tree_cfg_noloop`, the flow is:
1. Optionally protect loop headers by creating forwarders for multi-entry headers before destructive CFG changes.
2. Allocate `cfgcleanup_altered_bbs`.
3. Run `cleanup_control_flow_pre`, a preorder traversal from ENTRY that simplifies terminators, removes dead outgoing edges, recognizes dead abnormal-return edges, handles `setjmp`/`receiver` special cases, and deletes unreachable blocks afterward.
4. Optionally `update_ssa` if the caller requested SSA maintenance.
5. Ensure dominators exist, enable case-label recording, and scan all basic blocks for forwarder removal or merge opportunities via `cleanup_tree_cfg_bb`.
6. Reprocess blocks from `cfgcleanup_altered_bbs`, alternating `cleanup_control_flow_bb` and `cleanup_tree_cfg_bb` until the bitmap is empty.
7. Stop case recording, free the bitmap, compact block numbering if SCEV is inactive, verify flow info, and mark loops for fixup if CFG changes invalidated loop estimates.

Key local transformations:
- `cleanup_control_flow_bb` removes dead EH edges, simplifies `COND`/`SWITCH`, folds determinable computed gotos, and prunes fallthrough after noreturn calls.
- `maybe_remove_forwarder_block` is the central forwarder elimination routine. It enforces many safety checks: no abnormal/EH hazards, no entry/exit misuse, compatible PHI alternatives, loop-header/latch preservation, debug-statement relocation, label migration, dominator updates, and optional edge splitting when merging PHI-carrying forwarders.
- `fixup_noreturn_call` splits blocks if needed, strips removable LHS values, rewrites SSA defaults for removed SSA LHS names, and marks the call control-altering so a later cleanup pass can remove fallthrough.

The pass layer uses this infrastructure in two places:
- `pass_merge_phi::execute` removes PHI-carrying forwarders with `maybe_remove_forwarder_block(..., true)`.
- `execute_cleanup_cfg_post_optimizing` runs `execute_fixup_cfg`, `cleanup_tree_cfg`, unreachable-handler and dead-label cleanup, case regrouping, optional recreation of degenerate-PHI forwarders for out-of-SSA quality, and a final `__builtin_unreachable` trap/infinite-loop fixup before RTL.

## Dependencies
- Heavy integration with CFG, SSA, dominators, loops, case-label recording, scalar evolution, EH cleanup, gimple folding, tree matching, and callgraph APIs.
- Includes and uses `cfghooks.h`, `cfgcleanup.h`, `cfganal.h`, `tree-eh.h`, `tree-ssa*.h`, `cfgloop.h`, `tree-scalar-evolution.h`, `tree-into-ssa.h`, `cgraph.h`, `gimple-fold.h`, and related GIMPLE iteration/dumping support.

## Integration points
- Exposes `cleanup_tree_cfg`, `fixup_noreturn_call`, `phi_alternatives_equal`, `canonicalize_bool_cond`, and callgraph-aware unreachable-block deletion for reuse by other passes.
- Cooperates with loop maintenance through `fix_loop_structure`, `rewrite_into_loop_closed_ssa`, `free_numbers_of_iterations_estimates`, and `scev_reset`.
- Couples to EH maintenance via `gimple_purge_dead_eh_edges`, `maybe_remove_unreachable_handlers`, and abnormal-edge handling.
- Late pipeline integration occurs through the `mergephi` and `optimized` GIMPLE passes.

## Risks
- The file intentionally operates when incoming SSA may temporarily be invalid; ordering is critical. Moving PHI-related work earlier than edge pruning would risk propagating malformed SSA.
- Forwarder removal is correctness-sensitive around abnormal edges, EH landing pads, nonlocal labels, and loop headers/latches; relaxing guards can break out-of-SSA, EH region legality, or loop analysis.
- `cleanup_control_flow_pre` temporarily lies about dominator availability so `remove_edge_and_dominated_blocks` only removes edges; that is a fragile contract with CFG infrastructure.
- SCEV cache stability matters: block renumbering is suppressed while SCEV is initialized because the cache is indexed by block number.
- `delete_unreachable_blocks_update_callgraph` must walk clone trees and remove inline edges consistently; mistakes leave stale callgraph nodes or clones.

## Test/build signals
- Internal checks: `gcc_checking_assert`, `checking_verify_dominators`, `checking_verify_flow_info`, `checking_verify_loop_structure`.
- Runtime success signals include successful SSA updates, valid dominators after merges, preserved loop structure, and no stale dead EH edges.
- Late-pass behavior is observable through dump hooks and final-insn compare-debug support in `execute_cleanup_cfg_post_optimizing`.
