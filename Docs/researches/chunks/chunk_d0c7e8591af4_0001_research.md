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
