# Research: sources/gcc/gcc/tree-cfg.h

## Purpose
`tree-cfg.h` is the public interface for GCC's GIMPLE/tree control-flow graph utilities. It exposes CFG initialization, inspection, verification, edge/switch helpers, region duplication, loop/debug dumping, EH and abnormal-edge cleanup hooks, and block/edge transformation entry points used by middle-end passes.

## Important APIs/data structures
- `PENDING_STMT(e)` aliases `edge->insns.g` as the pending statement slot for edge insertion.
- CFG lifecycle and labels: `init_empty_tree_cfg_for_function`, `init_empty_tree_cfg`, `start_recording_case_labels`, `end_recording_case_labels`, `label_to_block`, `cleanup_dead_labels`.
- Switch/control helpers: `get_cases_for_edge`, `group_case_labels_stmt`, `group_case_labels`, `find_taken_edge`, `find_case_label_for_value`, `find_taken_edge_switch_expr`, `gimple_switch_label_bb`, `gimple_switch_default_bb`, `gimple_switch_edge`, `gimple_switch_default_edge`, `generate_range_test`.
- Statement classification and CFG queries: `computed_goto_p`, `stmt_can_make_abnormal_goto`, `get_abnormal_succ_dispatcher`, `is_ctrl_stmt`, `is_ctrl_altering_stmt`, `simple_goto_p`, `stmt_ends_bb_p`, `gimple_seq_unreachable_p`, `assert_unreachable_fallthru_edge_p`, `cond_only_block_p`, `single_noncomplex_succ`.
- GIMPLE/CFG inspection: `gimple_debug_bb`, `gimple_debug_cfg`, `gimple_dump_cfg`, `dump_cfg_stats`, `verify_gimple_in_seq`, `verify_gimple_in_cfg`, `first_stmt`, `last_nondebug_stmt`, `last_and_only_stmt`, `gimple_block_label`, `get_virtual_phi`.
- CFG transforms: `add_phi_args_after_copy_bb`, `add_phi_args_after_copy`, `split_edge_bb_loc`, `split_critical_edges`, `insert_cond_bb`, `copy_phi_arg_into_existing_phi`, `make_forwarders_with_degenerate_phis`, `remove_edge_and_dominated_blocks`.
- SESE/SEME helpers: `gimple_duplicate_seme_region`, `gimple_duplicate_sese_tail`, `gather_blocks_in_sese_region`, `verify_sese`, `move_sese_region_to_fn`.
- Inline helpers: `should_remove_lhs_p` only allows dropping fixed-size, non-addressable call LHS values; `split_edges_for_insertion` is a convenience wrapper over `split_critical_edges(true)`.

## Control flow
The header itself has no runtime logic beyond two inline helpers. `should_remove_lhs_p` enforces a safety gate for noreturn/LHS rewriting by checking `TYPE_SIZE_UNIT` is a constant and the result type is not addressable. `split_edges_for_insertion` standardizes the "split for edge insertion" mode used before injecting statements on critical edges.

## Dependencies
- Relies on GCC middle-end node types such as `tree`, `gimple`, `gphi`, `gcall`, `gswitch`, `edge`, `basic_block`, `function`, `loop`, and `dump_flags_t`.
- Assumes the tree and CFG core headers provide edge/block layout, SSA form, and dump/loop infrastructure.

## Integration points
- Included by CFG cleanup, SSA, loop, and lowering passes that need to inspect or mutate GIMPLE CFGs.
- The `should_remove_lhs_p` policy is consumed by noreturn-call cleanup code, notably in `tree-cfgcleanup.cc`.
- SESE duplication and switch-edge helpers are cross-cutting services for loop transforms and region cloning.

## Risks
- This is a wide, shared interface: subtle semantic changes can ripple into CFG cleanup, loop repair, SSA updates, and EH edge management.
- Helpers that assume valid CFG/SSA state, such as phi-copy or switch-edge lookup, are easy to misuse if called before CFG normalization.
- `should_remove_lhs_p` is deliberately conservative; weakening it risks invalid temporaries for variable-sized or addressable results.

## Test/build signals
- The header exports verification and debug hooks (`verify_gimple_in_cfg`, `gimple_dump_cfg`, `dump_cfg_stats`) that are the primary correctness signals for callers.
- Build-time signal is compatibility with the many middle-end passes that include this header; signature drift here would cause broad compile failures.
