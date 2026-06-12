# Research: sources/gcc/gcc/tree-cfg.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d0c7e8591af4_0001: lines 1-9328
- chunk_bbf82bf76dd1_0002: lines 9329-10767

## Synthesized Findings

### chunk_d0c7e8591af4_0001 lines 1-9328

# Chunk Research: chunk_d0c7e8591af4_0001

Source path: `sources/gcc/gcc/tree-cfg.cc`
Line range: 1-9328

## Scope and Role

This chunk contains most of GCC's GIMPLE/tree control-flow graph implementation.  It covers the build-CFG pass, basic-block construction from GIMPLE sequences, edge construction for control statements, label and switch-case normalization, CFG verification, GIMPLE statement/type verification, block merge/split/redirect/duplicate hooks, SESE region duplication and outlining, function and loop dumping utilities, fake exit-edge insertion, EH/abnormal-edge purging, and the `gimple_cfg_hooks` table used by generic CFG infrastructure.

The chunk ends immediately after the `gimple_cfg_hooks` definition and the full `split_critical_edges` implementation plus pass wrapper.  Later lines begin helper APIs such as `insert_cond_bb`, switch edge queries, return/unused-result warning passes, CFG fixup, forwarder creation, GT hooks, and selftests; those are outside this requested range except where visible prototypes or hook references point to them.

## Visible APIs and Entry Points

- CFG initialization and pass construction: `init_empty_tree_cfg_for_function`, `init_empty_tree_cfg`, `make_pass_build_cfg`, and the anonymous `pass_build_cfg` class around `execute_build_cfg`.
- CFG build internals: `build_gimple_cfg`, `make_blocks`, `make_blocks_1`, `create_bb`, `make_edges`, `make_edges_bb`, `handle_abnormal_edges`, `make_cond_expr_edges`, `make_gimple_switch_edges`, `make_goto_expr_edges`, `make_gimple_asm_edges`, and `gimple_find_sub_bbs`.
- Label and switch helpers: `cleanup_dead_labels`, `group_case_labels`, `group_case_labels_stmt`, `start_recording_case_labels`, `end_recording_case_labels`, `get_cases_for_edge`, `label_to_block`, `gimple_block_label`, `find_case_label_for_value`, `find_taken_edge`, and `find_taken_edge_switch_expr`.
- CFG query helpers: `computed_goto_p`, `gimple_seq_unreachable_p`, `assert_unreachable_fallthru_edge_p`, `get_abnormal_succ_dispatcher`, `single_noncomplex_succ`, `stmt_can_make_abnormal_goto`, `is_ctrl_stmt`, `is_ctrl_altering_stmt`, `simple_goto_p`, `stmt_ends_bb_p`, `first_stmt`, `last_nondebug_stmt`, `last_and_only_stmt`, `split_edge_bb_loc`, `get_virtual_phi`, and `stmt_can_terminate_bb_p`.
- SSA and special-call maintenance: `replace_uses_by`, `notice_special_calls`, `clear_special_calls`, `fold_loop_internal_call`, `gather_ssa_name_hash_map_from`, and PHI-update helpers such as `add_phi_args_after_copy`, `add_phi_args_after_copy_bb`, `copy_phi_arg_into_existing_phi`.
- Verification APIs: `verify_gimple_in_seq`, `verify_gimple_in_cfg`, `verify_eh_throw_stmt_node`, plus the internal statement/type validators for references, calls, assignments, returns, gotos, switches, debug stmts, labels, conds, PHIs, transactions, node sharing, locations, and flow info.
- CFG mutation hooks implemented for generic CFG users: `gimple_redirect_edge_and_branch`, `gimple_redirect_edge_and_branch_force`, `gimple_can_remove_branch_p`, `remove_bb`, `gimple_split_block`, `gimple_move_block_after`, `gimple_can_merge_blocks_p`, `gimple_merge_blocks`, `gimple_can_duplicate_bb_p`, `gimple_duplicate_bb`, `gimple_split_edge`, `gimple_make_forwarder_block`, `gimple_empty_block_p`, `gimple_split_block_before_cond_jump`, `gimple_execute_on_growing_pred`, and `gimple_execute_on_shrinking_pred`.
- Region transformation APIs: `gimple_duplicate_seme_region`, `gimple_duplicate_sese_tail`, `gather_blocks_in_sese_region`, `verify_sese`, and `move_sese_region_to_fn`.
- Dump/debug APIs: `gimple_debug_bb`, `gimple_debug_bb_n`, `gimple_debug_cfg`, `gimple_dump_cfg`, `dump_cfg_stats`, `debug_cfg_stats`, `dump_function_to_file`, `debug_function`, `print_loops_bb`, `print_loop_info`, `print_loops`, `debug`, `debug_verbose`, `debug_loops`, `debug_loop`, and `debug_loop_num`.
- Edge cleanup and critical-edge pass: `remove_edge_and_dominated_blocks`, `gimple_purge_dead_eh_edges`, `gimple_purge_all_dead_eh_edges`, `gimple_purge_dead_abnormal_call_edges`, `gimple_purge_all_dead_abnormal_call_edges`, `split_critical_edges`, and `make_pass_split_crit_edges`.
- The visible exported hook table is `const struct cfg_hooks gimple_cfg_hooks`, binding all implemented GIMPLE CFG operations to GCC's generic `cfghooks` interface.

## Core State and Data Structures

- `initial_cfg_capacity` seeds the basic-block and label-to-block vectors for a new function CFG.
- `edge_to_cases` maps CFG edges to chains of `CASE_LABEL_EXPR`s when switch-case recording is enabled.  The temporary chains use `CASE_CHAIN` and are cleaned by `edge_to_cases_cleanup`.
- `touched_switch_bbs` tracks switch-ending blocks whose case labels were edited through the edge-to-case cache, so `end_recording_case_labels` can regroup them.
- `bb_to_omp_idx` maps basic-block indexes to OpenMP structured-region indexes during CFG construction.  It prevents abnormal/computed-goto factoring from crossing OpenMP SESE region boundaries.
- `cfg_stats` currently records merged leading-label counts for CFG statistics dumps.
- `replace_decls_d` and `move_stmt_d` carry state for cloning/moving declarations, SSA names, labels, EH regions, and source blocks when outlining SESE regions into another function.
- The code uses GCC global/function state heavily: `cfun`, `current_function_decl`, `current_loops`, `profile_status_for_fn`, `basic_block_info_for_fn`, `label_to_block_map_for_fn`, PHI lists, EH landing pads/regions, loop metadata, SSA default defs, immediate-use chains, dominance info, profile counts/probabilities, statement histograms, and dump flags/files.
- `gimple_cfg_hooks` is the central integration state for this chunk.  It advertises this file's GIMPLE implementations to generic CFG routines such as `split_block`, `redirect_edge_and_branch`, `delete_basic_block`, edge-predicate updates, loop duplication, edge insertion flushing, and profile accounting.

## Control Flow

- `execute_build_cfg` reads the current function body, calls `build_gimple_cfg`, clears the raw body sequence, optionally dumps scope blocks, runs CFG cleanup, releases temporary OpenMP indexes, initializes loop information without CFG modifications, and then folds/removes loop annotation internal calls.
- `build_gimple_cfg` registers GIMPLE CFG hooks, initializes an empty CFG, creates blocks, ensures a nonempty function has at least one real block, grows block arrays, removes dead labels, merges switch case ranges, creates edges, assigns discriminators, then cleans labels again.
- `make_blocks` first moves debug marker statements that precede labels to after those labels to avoid debug-only block splits.  It then delegates to `make_blocks_1`, which walks a GIMPLE sequence, starts new blocks at labels/returns-twice/internal PHI starts or after control-altering statements, sets `gimple_bb`, initializes call control-altering flags, and inserts temporaries for abnormal-goto-producing statements with register LHSs.
- `make_edges` adds entry-to-first-block fallthrough, scans each block through `make_edges_bb`, and records blocks that need computed-goto or nonlocal-goto abnormal handling.  It then builds dispatcher/factoring blocks for forced labels, nonlocal labels, and returns-twice/setjmp-like calls, separately per OpenMP region when needed.
- `make_edges_bb` maps terminal GIMPLE codes to CFG edges: returns to EXIT, cond/switch/goto/asm to label blocks, EH statements to EH edges, calls to EH/abnormal/exit/fallthrough edges based on flags, OMP constructs through OpenMP helpers, and transactions to normal/uninstrumented/abort labels.
- `cleanup_dead_labels` selects one main leading label per block, rewrites branch/switch/asm/goto/transaction/EH references to it, updates EH landing-pad metadata, and removes redundant artificial labels while preserving user, nonlocal, and forced labels.
- `group_case_labels_stmt` compresses sorted consecutive switch cases with identical destination blocks and drops cases whose destination is the default block.
- `assign_discriminators` gives same-line statements and edge/PHI locations distinct discriminators across blocks, call split points, and multi-successor edges for better profile/debug attribution.
- Block merging first checks shape and semantic constraints in `gimple_can_merge_blocks_p`; `gimple_merge_blocks` then eliminates or copies single-argument PHIs, moves/preserves special labels, merges counts and sequences, and marks CFG-cleanup-altered blocks.
- Edge redirection updates both CFG edges and the controlling GIMPLE statement.  Conds usually need only edge redirection; switches rewrite case labels, using `edge_to_cases` if active; asm label operands are rewritten; returns may be removed into fallthrough; EH dispatch and transactions update their region/label payloads; abnormal edges are rejected.
- Edge splitting preserves PHI argument order by temporarily detaching destination PHIs while redirecting the original edge through a new fallthrough block.
- Duplication APIs copy PHIs and statements, create new SSA defs, duplicate EH and histogram metadata, remap dependence cliques if requested, and then add PHI arguments for outgoing copied edges by matching originals and copies.
- SESE/SEME duplication routines copy regions, redirect entry edges, repair dominance and loop headers/latches, scale profile data, move or remove copied exit conditions, and rebuild PHI arguments.
- `move_sese_region_to_fn` outlines an existing region into a new function CFG.  It collects dominated blocks, detaches entry/exit edges, initializes the destination CFG/EH/loops, moves loop subtrees, remaps loop-distribution alias calls, moves every block and its labels/statements/operands/EH metadata/histograms, duplicates block-local variables, releases replaced SSA names in version order, reconnects destination entry/exit, and leaves a replacement block in the original CFG.
- `verify_gimple_in_seq` recursively verifies raw GIMPLE sequences before CFG form.  `verify_gimple_in_cfg` verifies PHIs, statements, operand sharing, source locations, EH throw tables, histograms, and optionally raises an internal error.  `gimple_verify_flow_info` verifies CFG shape and edge flags after CFG construction/mutation.
- `gimple_flow_call_edges_add` adds fake exit edges for calls/asm/statements that might terminate execution without explicit CFG representation, splitting blocks when such statements are not last and guarding the last real block's fallthrough edge from accidental fake-edge folding.
- `remove_edge_and_dominated_blocks` removes an edge and, when dominator information is available and the destination becomes dominated solely through that edge, deletes dominated blocks and repairs dominance/loop state.  EH and abnormal-edge purge helpers use it after statements are simplified to nonthrowing/nonabnormal forms.
- `split_critical_edges` wraps repeated `split_edge` calls in switch-case recording to avoid repeated full switch scans, splitting critical non-abnormal edges and, for edge-insertion preparation, additional edges whose sources end in control-flow statements and whose destinations cannot receive direct insertions.

## Verification Logic and Invariants

- GIMPLE reference verification enforces valid top-level reference forms, lvalue requirements, scalar/vector/bit-field sizes, MEM_REF/TARGET_MEM_REF address and offset shape, dependence-clique bounds, addressability bits, and recomputed `TREE_CONSTANT`/`TREE_SIDE_EFFECTS`.
- Call verification distinguishes internal vs external call targets, validates call address type, LHS form and return conversion, static chains, builtin unreachable/trap argument stripping, `.DEFERRED_INIT` size consistency, and broad argument GIMPLE-ness.
- Assignment verification is split by RHS class and checks many tree-code-specific contracts: scalar/vector conversions, fixed-point conversions, vector unpack/pack/widen operations, pointer arithmetic/difference, comparisons, conditional/vector conditional expressions, bit insertion, dot products, constructors, nontemporal stores, clobbers, and memory loads/stores.
- Switch verification requires a GIMPLE value integral index, default case first with empty bounds/chain, sorted non-overlapping case labels, consistent case-label types, and no stale `CASE_CHAIN`.
- CFG flow verification enforces empty ENTRY/EXIT IL, initialized/compatible profile counts and probabilities when full-profile mode is active, correct label map/context/ordering, no labels or control-flow statements in the middle of a basic block, returns-twice placement constraints, EH-edge consistency, proper edge flags for cond/goto/return/switch/EH-dispatch terminators, and valid dominators when available.
- Tree-sharing checks reject shared expression nodes except for types/decls/SSA names/identifiers/case labels/OpenMP variants/min invariants/error nodes.
- Location checks ensure statement, expression, PHI argument, and edge locations reference blocks in the function's block tree; debug/value expressions are also checked for embedded block locations where they should not have them.
- PHI maintenance is bound to edge-vector changes through `gimple_execute_on_growing_pred` and `gimple_execute_on_shrinking_pred`, which reserve or remove PHI arguments as predecessor edges are added/removed.

## Dependencies

- GCC CFG infrastructure: `basic_block`, `edge`, `cfghooks`, block arrays, edge flags, dominators, CFG cleanup state, loop structures, profile counts/probabilities, and generic operations such as `make_edge`, `split_block`, `redirect_edge_and_branch`, `copy_bbs`, and `iterate_fix_dominators`.
- GIMPLE APIs: statement classes and iterators, PHI iterators, GIMPLE builders, operand walkers, SSA operand update APIs, immediate-use iterators, debug statement support, and pretty printers.
- Tree/type APIs: `tree`, type predicates, tree-code classes, constants, labels, declarations, source locations, `BLOCK` trees, `DECL_*` flags, `TREE_ADDRESSABLE`, `TREE_CONSTANT`, and conversion/type-compatibility helpers.
- EH infrastructure: landing pads, EH regions, EH dispatch edges, statement-to-landing-pad tables, `make_eh_edge`, `redirect_eh_edge`, duplicate/move EH region helpers, and EH verifier helpers.
- OpenMP and transaction-memory code: `omp_make_gimple_edges`, OpenMP region indexes, OMP GIMPLE statement classes, transaction labels, and TM ending builtins.
- Loop and SSA subsystems: loop annotations, loop copy/duplication, loop exit rescans, loop iteration estimate cleanup, loop distribution alias internal calls, loop closed SSA checks, SSA default defs, SSA name release, and PHI argument mapping.
- Diagnostics/dumps/profiling: `error`, `warning_at`, debug/dump printers, `dump_file`, `dump_flags`, sanitizer attribute printing, histograms, value/profile helpers, and hot basic-block threshold printing.
- Several hook table entries are implemented outside this chunk or in included units, including `gimple_dump_bb`, graph/SARIF dump helpers, prediction helpers, `gimple_duplicate_loop_body_to_header_edge`, `extract_true_false_edges_from_block`, and `flush_pending_stmts`.

## Risks and Fragile Points

- `edge_to_cases` temporarily stores switch case chains in `CASE_CHAIN`, a field that must be cleared before leaving recording mode.  Failing to call `end_recording_case_labels` or redirecting switch edges without regrouping touched blocks can leave stale case chains or unmerged case vectors.
- Abnormal edge factoring is constrained by OpenMP SESE regions through `bb_to_omp_idx`.  Incorrect region indexing can create illegal control transfers across structured-region boundaries.
- CFG construction removes simple gotos after creating edges and clears cond labels; code that expects original label operands after CFG build will see normalized/implicit CFG state instead.
- `remove_bb` preserves forced/nonlocal labels by moving them to other blocks, and may strip nonlocal semantics to forced-label semantics for unreachable labels.  Misplacing these labels can break computed gotos, assigned gotos, or diagnostics.
- Many mutation routines assume current global `cfun` and current CFG hooks point at the function being edited.  `move_sese_region_to_fn` explicitly pushes/pops functions because generic helpers are not CFG-parameterized.
- `gimple_split_edge` temporarily removes destination PHIs to preserve argument order.  Any change that introduces side effects between PHI detachment and restoration risks corrupting PHI ownership/order.
- Region duplication and outlining do not update every possible analysis automatically.  Callers are responsible for profile repair in some APIs, and SSA webs/dominance/loop metadata have narrow assumptions documented in the comments.
- `move_sese_region_to_fn` mutates loop trees, EH maps, label maps, local declarations, SSA default defs, histograms, and CFG arrays across two functions.  Partial failure would be difficult to recover from; most invalid inputs are guarded by assertions rather than graceful errors.
- The verifier's type rules intentionally include compatibility exceptions for historical frontend/LTO behavior, vector constants, void-pointer-like cases, and opaque builtins.  Tightening them can break accepted IL from other passes.
- Fake exit-edge insertion depends on avoiding conversion of a real final fallthrough-to-exit edge into a fake edge.  The dummy-edge insertion for the last block is subtle and important for profiling correctness.
- `remove_edge_and_dominated_blocks` relies on valid dominator information.  Without dominators it only removes the edge; with dominators it can delete large dominated regions and mark loops for fixup/removal.
- The critical-edge splitter avoids abnormal edges and uses the switch recording cache for performance.  Splitting during iteration can create new blocks and mutate edge vectors, so iterator usage and recording lifetime are sensitive.

## Unresolved Cross-Chunk References

- The chunk stops before `insert_cond_bb`, `gimple_switch_label_bb`, `gimple_switch_default_bb`, `gimple_switch_edge`, `gimple_switch_default_edge`, `cond_only_block_p`, warning passes, `execute_fixup_cfg`, forwarder construction, GT/PCH hooks, and selftests; those continue after line 9328.
- `gimple_cfg_hooks` references dump, graph/SARIF, prediction, loop-body duplication, conditional-edge extraction, and pending-statement flushing helpers whose implementations are outside this chunk or in other source files.
- `pass_split_crit_edges` is visible, but later code likely consumes the `PROP_no_crit_edges` property and uses insertion helpers defined after the line range.
- The verifier calls lower-level EH, histogram, dominance, tree, GIMPLE, OpenMP, and profile validators implemented elsewhere; this chunk shows how their results are integrated but not their internals.
- SESE moving depends on external cloning and EH helpers such as `duplicate_eh_regions`, `copy_bbs`, `duplicate_loop`, `duplicate_subloops`, `maybe_duplicate_eh_stmt_fn`, and `tree_map` hashing/equality definitions.
- The build-CFG pass calls `cleanup_tree_cfg`, `loop_optimizer_init`, and many OpenMP/EH edge constructors whose behavior is not fully explained in this file range.
- Later chunk(s) are needed to document the remaining public APIs in `tree-cfg.cc`, the final pass wrappers, generated GT support, and selftest coverage.


### chunk_bbf82bf76dd1_0002 lines 9329-10767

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

