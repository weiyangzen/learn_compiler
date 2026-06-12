# Chunk Research: chunk_bbf82bf76dd1_0002

Source: `sources/gcc/gcc/tree-cfg.cc`, lines 9329-10767.

## Scope

This chunk starts at the tail of the `gimple_cfg_hooks` initializer, then defines CFG utility entry points, several GIMPLE passes, post-IPA CFG fixup logic, PHI-degenerate forwarder creation, `edge_def` GC/PCH marking support, and `CHECKING_P` CFG selftests. It ends at the file's final `#endif`, so no function is partially cut off at the requested end boundary.

## APIs and Entry Points

- `gimple_cfg_hooks` tail binds generic CFG hook slots to GIMPLE implementations, including merge, duplicate, split, forwarder, loop-versioning, edge extraction, pending statement flush, empty-block, split-before-cond-jump, and profile-accounting hooks.
- `unsigned int split_critical_edges(bool for_edge_insertion_p = false)` splits non-abnormal critical edges and, when requested, extra edges that would otherwise force edge-insertion commit code to split later.
- `make_pass_split_crit_edges(gcc::context *)` constructs pass `"crited"`, which requires `PROP_cfg` and provides `PROP_no_crit_edges`.
- `basic_block insert_cond_bb(basic_block bb, gimple *stmt, gimple *cond, profile_probability prob)` splits a block after `stmt`, inserts a `GIMPLE_COND`, creates a true-side empty block, adjusts false/true edge probabilities, and updates dominator/loop metadata when present.
- `void extract_true_false_edges_from_block(basic_block, edge *, edge *)` maps a two-successor conditional block's edge flags to true/false outputs.
- `bool extract_true_false_controlled_edges(basic_block dom, basic_block phiblock, edge *, edge *)` identifies the two incoming edges to a two-predecessor PHI block controlled by true/false paths from an immediate-dominator predicate.
- `void generate_range_test(basic_block bb, tree index, tree low, tree high, tree *lhs, tree *rhs)` emits unsigned range-check arithmetic before the last statement in `bb`.
- Switch helpers: `gimple_switch_label_bb`, `gimple_switch_default_bb`, `gimple_switch_edge`, and `gimple_switch_default_edge`.
- `bool cond_only_block_p(basic_block)` recognizes blocks with no PHIs and only debug statements, `GIMPLE_NOP`, `GIMPLE_PREDICT`, and/or `GIMPLE_COND`.
- `make_pass_warn_function_return`, `make_pass_warn_unused_result`, and `make_pass_fixup_cfg` construct local `gimple_opt_pass` classes for return diagnostics, unused-result diagnostics, and CFG fixup.
- `unsigned int execute_fixup_cfg(void)` is an exported fixup routine also called directly by IPA/profile users.
- `bool make_forwarders_with_degenerate_phis(function *fn, bool skip_ifcvtable = false)` creates common forwarder blocks for groups of incoming edges that feed identical values to all non-virtual PHIs.
- `gt_ggc_mx(edge_def *)`, `gt_pch_nx(edge_def *)`, and `gt_pch_nx(edge_def *, gt_pointer_operator, void *)` provide generated-style GC/PCH support for CFG edges.
- Under `CHECKING_P`, `selftest::tree_cfg_cc_tests()` runs three local CFG tests: linear chain, diamond, and fully connected subgraph.

## State

- `split_critical_edges` mutates the current function CFG through `split_edge` and temporarily enables switch case-label recording with `start_recording_case_labels` / `end_recording_case_labels`.
- `insert_cond_bb` changes block layout, edge flags/probabilities, block counts, dominator info, and loop membership. It assumes the inserted condition is already a valid `GIMPLE_COND`.
- Return-warning pass state is diagnostic state: it may suppress `OPT_Wreturn_type` on the function decl after one successful warning, and in noreturn functions it replaces visible `GIMPLE_RETURN` statements with `__builtin_unreachable` and removes corresponding exit edges.
- `do_warn_unused_result` is recursive over pre-CFG nested GIMPLE sequences and only emits diagnostics. It does not rewrite statements.
- `execute_fixup_cfg` mutates call statements, EH/abnormal edges, unreachable terminators, profile counts, SSA worklists, loop-state flags, and the cgraph edge set for newly inserted `__builtin_unreachable` calls before inlining.
- `maybe_remove_writeonly_store` removes eligible stores to IPA-marked write-only static/external variables, unlinks VDEFs, releases defs, and records RHS SSA names for simple DCE.
- `make_forwarders_with_degenerate_phis` mutates CFG topology, invalidates dominator info, updates profile counts, preserves irreducible-loop flags, clears redirected edge var maps, and may insert a virtual PHI in the new forwarder.
- GC/PCH support marks `edge_def` members `src`, `dest`, `insns.g` or `insns.r`, and the block embedded in `goto_locus`; the local `block` variable is a copied `LOCATION_BLOCK`, not written back to the location.
- Selftests create temporary `cfun` state with `push_struct_function`, initialize an empty tree CFG, create blocks/edges, compute/free dominance data, and finally `pop_cfun`.

## Dependencies

- CFG primitives and hooks: `basic_block`, `edge`, `edge_iterator`, `FOR_ALL_BB_FN`, `FOR_EACH_BB_FN`, `FOR_EACH_EDGE`, `EDGE_*` macros, `split_edge`, `split_block`, `make_edge`, `make_single_succ_edge`, `redirect_edge_and_branch_force`, and `redirect_edge_var_map_clear`.
- GIMPLE APIs: statement iterators, `gimple_code`, `gsi_*`, `gimple_build`, `gimple_convert`, `gimple_call_*`, `gimple_return_*`, `gimple_switch_*`, `gphi_iterator`, `create_phi_node`, `add_phi_arg`, and `SET_PHI_ARG_DEF`.
- Analysis/metadata: dominator APIs, loop APIs, profile count/probability types, EH cleanup helpers, abnormal-edge purge helpers, `simple_dce_from_worklist`, SSA update TODO flags, and cgraph/varpool nodes.
- Diagnostic and option state: `targetm.warn_func_return`, `warn_return_type`, `warning_suppressed_p`, `warning_at`, `suppress_warning`, `flag_warn_unused_result`, `OPT_Wreturn_type`, and `OPT_Wunused_result`.
- Tree/type helpers: `TREE_TYPE`, `TREE_THIS_VOLATILE`, `VOID_TYPE_P`, `range_check_type`, `fold_convert`, `const_binop`, `CASE_LABEL`, `label_to_block`, `get_base_address`, and `iterative_hash_expr`.
- Build and runtime support: pass manager classes (`gimple_opt_pass`, `pass_data`), GC/PCH generated hooks (`gt_ggc_mx_*`, `gt_pch_nx_*`), and selftest assertions under `CHECKING_P`.

## Control Flow

- `split_critical_edges` walks all current-function blocks and successor edges. Critical, non-abnormal edges are split. In edge-insertion mode, it also splits non-abnormal edges from non-entry blocks to destinations with multiple predecessors, PHIs, or EXIT, provided the source ends with a block-ending statement other than ordinary return or `__builtin_return`.
- `insert_cond_bb` first calls `split_block`, then inserts the condition at the new end of the original block, constructs a true edge to a fresh empty block, routes that block to the former fallthrough destination, converts the original split edge to false, and updates only the local dominance/loop facts it can derive.
- `extract_true_false_controlled_edges` examines exactly `EDGE_PRED(phiblock, 0)` and `EDGE_PRED(phiblock, 1)`. Each must either be the predicate's true/false edge directly, or come from a block dominated by the single-predecessor destination of that true/false edge. Both true and false classifications must be found.
- Return warnings first respect the target hook. Noreturn functions with any path to EXIT are warned; explicit returns are rewritten to unreachable and their exit edges removed. Non-void functions then warn on `return;` edges to EXIT or on frontend/UBSan missing-return unreachable calls in successorless blocks.
- Unused-result warnings recursively enter `GIMPLE_BIND`, `GIMPLE_TRY`, `GIMPLE_CATCH`, and `GIMPLE_EH_FILTER`. For naked non-internal calls without suppression, the call type's `warn_unused_result` attribute controls whether a warning is emitted.
- `execute_fixup_cfg` optionally rescales profile counts to match the current cgraph node count, scans every statement, refreshes pure/const calls in SSA, fixes noreturn calls, removes write-only stores or call LHSs, purges dead EH/abnormal edges after the last statement, and inserts `__builtin_unreachable` in successorless blocks without a valid terminating control transfer.
- `make_forwarders_with_degenerate_phis` skips blocks with fewer than three predecessors, loop headers, and abnormal predecessors. It hashes one template non-virtual PHI's arguments, filters unsafe edges, groups equal arguments, verifies the same equality across all non-virtual PHIs, skips the all-edges-degenerate case, then splits one edge and redirects the rest of the group through the new forwarder.
- Selftests each register GIMPLE CFG hooks, create a function and CFG shape, assert block/edge counts, compute dominators and post-dominators, assert immediate-dominator relationships, free the dominance info, and pop the temporary function.

## Risks and Edge Cases

- `split_critical_edges` depends on `end_recording_case_labels` being reached; there is no RAII guard around the start/end pair.
- `extract_true_false_edges_from_block` assumes exactly two successors and meaningful `EDGE_TRUE_VALUE` / `EDGE_FALSE_VALUE` flags. It does not validate either condition locally.
- `extract_true_false_controlled_edges` assumes `phiblock` has two predecessors; callers must enforce that shape or `EDGE_PRED(bb, 1)` is unsafe.
- `generate_range_test` inserts before `gsi_last_bb(bb)`. Blocks without a suitable last statement would make the insertion position questionable; visible callers likely use it for switch/range lowering blocks with terminators.
- `pass_warn_function_return::execute` dereferences `*gsi_last_bb(e->src)` and `*gsi_last_bb(bb)` in several places; empty predecessor or successorless blocks are assumed not to reach those paths unless handled by surrounding CFG invariants.
- `do_warn_unused_result` reads `TYPE_ATTRIBUTES(ftype)` without a visible null check for `ftype`; correctness depends on non-internal calls having a valid function type.
- `maybe_remove_writeonly_store` calls `varpool_node::get(lhs)->writeonly` without checking for a null node after confirming a static/external `VAR_P`.
- `execute_fixup_cfg` can both rewrite statements and request `TODO_update_ssa | TODO_cleanup_cfg`; callers must honor returned TODO flags. When loops exist and cleanup is needed, it marks `LOOPS_NEED_FIXUP` rather than repairing loops immediately.
- `make_forwarders_with_degenerate_phis` intentionally avoids some loop and abnormal-edge cases. It frees dominator info before CFG rewrites and does not rebuild it. Its grouping depends on one template PHI, so the comments explicitly note non-optimal grouping when other PHIs have different equality partitions.
- PHI argument hashing may be unstable under debug info for non-constant/non-SSA operands; the code mitigates this by replacing hashes with `dest_idx` group ids and resorting only when needed.
- GC/PCH marking copies `LOCATION_BLOCK(e->goto_locus)` into a local `tree block`; if the marker/pointer operator can relocate the block, the visible code does not restore it into `goto_locus`.

## Unresolved Cross-Chunk References

- Earlier definitions in `tree-cfg.cc` implement many hook targets referenced by the initializer tail, including `gimple_merge_blocks`, `gimple_split_edge`, `gimple_make_forwarder_block`, `flush_pending_stmts`, `gimple_empty_block_p`, and related loop/profile helpers.
- `gimple_cfg_hooks` begins before this range, so the hook struct name and earlier fields are only partially visible here.
- `tree-cfg.h` declares the exported utilities from this chunk, and many users are outside this file: switch conversion/range analysis use switch-edge helpers; CFG cleanup uses `generate_range_test`, `execute_fixup_cfg`, and `make_forwarders_with_degenerate_phis`; SSA DCE also calls `make_forwarders_with_degenerate_phis`; loop invariant motion and SCCVN call `extract_true_false_controlled_edges`; phiopt/math opts use `cond_only_block_p`; IPA/profile/inliner code calls `execute_fixup_cfg`.
- Pass scheduling and registration for the four pass factory functions is outside this chunk, in the broader GCC pass manager setup.
- Implementations of core helpers such as `fixup_noreturn_call`, `maybe_clean_eh_stmt`, `gimple_purge_dead_eh_edges`, `gimple_purge_dead_abnormal_call_edges`, `range_check_type`, `simple_dce_from_worklist`, `empty_block_p`, and cgraph/varpool methods are outside this chunk.
- The selftest harness that invokes `selftest::tree_cfg_cc_tests()` and the definitions of `ASSERT_*`, `push_struct_function`, and `init_empty_tree_cfg_for_function` are outside this range.
