# Research: sources/gcc/gcc/sel-sched-ir.cc

## Purpose
This file implements the selective scheduler’s IR runtime for GCC. It is the operational layer behind `sel-sched-ir.h`: it manages fences, target/dependence/DFA contexts, virtual instructions, expression history and merging, availability sets, per-insn and per-basic-block caches, CFG surgery helpers, region construction, and outer-loop pipelining support used by the selective scheduler and pipeliner.

## Important APIs/Data Structures
- Global scheduler state includes `sel_global_bb_info`, `sel_region_bb_info`, `sched_lists_pool`, `current_succs`, `sel_common_sched_info`, `current_loop_nest`, `loop_nests`, `bbs_in_loop_rgns`, `rev_top_order_index`, `regset_pool`, `nop_pool`, `bb_note_pool`, `nop_pattern`, `exit_insn`, and `preheader_removed`.
- Fence lifecycle is implemented by `init_fences`, `add_clean_fence_to_fences`, `add_dirty_fence_to_fences`, `move_fence_to_fences`, `flist_clear`, and `fence_clear`. Each fence packages DFA `state_t`, dependency context, target context, executing insns, ready-tick cache, scheduling-cycle data, and boundary lists.
- Target-context helpers `create_target_context`, `set_target_context`, `reset_target_context`, and their private copy/free routines wrap `targetm.sched.*sched_context` hooks.
- Dependency-context helpers allocate, copy, reset, and advance `deps_desc` objects. `advance_deps_context` reuses sched-deps machinery to accumulate producer effects into a fence-local context.
- Virtual-instruction routines include `vinsn_init`, `vinsn_attach`, `vinsn_create`, `vinsn_copy`, `vinsn_detach`, `vinsn_equal_p`, `sel_vinsn_cost`, `create_vinsn_from_insn_rtx`, and `change_vinsn_in_expr`.
- Expression and AV-set routines include `copy_expr`, `copy_expr_onside`, `merge_expr_data`, `merge_expr`, `clear_expr`, `speculate_expr`, `mark_unavailable_targets`, `av_set_add`, `av_set_lookup`, `merge_with_other_exprs`, `av_set_union_and_clear`, `av_set_union_and_live`, `av_set_code_motion_filter`, and `av_set_leave_one_nonspec`.
- Per-insn and per-bb initialization flows through `sel_init_global_and_expr`, `sel_finish_global_and_expr`, `sel_init_bbs`, `sel_finish_bbs`, `init_lv_sets`, `free_lv_sets`, `create_initial_data_sets`, `free_data_sets`, `get_av_set`, and `get_av_level`.
- Dependence and readiness checks are implemented by `has_dependence_p` and `tick_check_p`.
- CFG and region manipulation entry points include `tidy_control_flow`, `purge_empty_blocks`, `sel_remove_insn`, `sel_split_edge`, `sel_create_recovery_block`, `sel_redirect_edge_and_branch`, `sel_redirect_edge_and_branch_force`, `sel_register_cfg_hooks`, `sel_unregister_cfg_hooks`, `sel_init_pipelining`, `sel_finish_pipelining`, `sel_find_rgns`, `sel_add_loop_preheaders`, and `sel_is_loop_preheader_p`.

## Control Flow
1. Initialization begins by setting up scheduler-wide support objects: `alloc_sched_pools`, `setup_nop_and_exit_insns`, `setup_nop_vinsn`, `sel_setup_sched_infos`, block/liveness vectors, and per-insn storage growth helpers.
2. `sel_init_global_and_expr` scans region basic blocks via the generic `sched_scan` driver. For each insn, it determines sched-group relationships, asm/unique/cannot-move properties, target speculation metadata, constructs a `vinsn`, initializes the canonical `expr`, and creates one-time per-insn caches such as liveness regsets, dependency bitmaps, transformed-insn tables, and deps context storage.
3. During scheduling, fences are created from successor positions by `init_fences`. Each fence owns copied machine state, dependency state, target context, cycle accounting, and boundary/path information. As code motion progresses, the scheduler uses AV-set utilities to carry candidate expressions forward, merge equivalent expressions, propagate liveness-based target availability, and filter expressions that can no longer legally move.
4. Readiness and legality decisions combine multiple analyses. `has_dependence_p` drives selective dependence checks through scheduler callbacks, while `tick_check_p` temporarily marks the dependency context read-only, analyzes the candidate insn against accumulated producers, and computes the extra cycles required relative to the fence’s current cycle.
5. The file also owns instruction materialization and movement. Helpers create new RTL from patterns or expressions, move existing insns, preserve selected reg notes, and update expression/vinsn ownership so transformed or cloned instructions remain visible to scheduler caches.
6. CFG updates are tightly coupled to scheduler metadata. When insns are removed or edges redirected, helpers such as `tidy_control_flow`, `maybe_tidy_empty_bb`, `sel_split_edge`, `sel_create_recovery_block`, and `sel_remove_bb` update region tables, dominators, loop latch information, basic-block note handling, live/availability data sets, and insn initialization for newly created jumps.
7. Outer-loop pipelining adds a second lifecycle. `sel_init_pipelining` prepares loop analysis and reverse-topological numbering, `sel_find_rgns` builds loop-first scheduling regions, preheaders may be removed or deferred by `sel_remove_loop_preheader`, and `sel_finish_pipelining` releases loop-auxiliary state and numbering tables.
8. Finalization tears down the same structures in reverse: per-insn and per-block caches are released by `sel_finish_global_and_expr`, note and list pools are freed, nop/exit sentinels are detached, and scheduler/loop resources are returned.

## Dependencies
- The implementation pulls in broad GCC backend infrastructure: RTL, CFG, loop analysis, DFA scheduling state, sched-deps, target hooks, dataflow (`df.h`), region scheduling support, note emission, and dominance utilities.
- Target-dependent behavior is significant. The file delegates context allocation/init/set/free and some speculation/copyability decisions to `targetm.sched` hooks and `targetm.cannot_copy_insn_p`.
- Dependence analysis depends on GCC’s generic scheduler callbacks (`sched_deps_info`, `deps_analyze_insn`, `haifa_note_reg_*`, `init_deps`, `deps_join`, `free_deps`).
- Region and block numbering rely on global scheduling tables such as `rgn_bb_table`, `RGN_*`, `BLOCK_TO_BB`, `BB_TO_BLOCK`, `nr_regions`, and `ebb_head`, which are managed outside this file.

## Integration Points
- `sel-sched.cc` consumes these facilities as the implementation substrate for the selective scheduler proper; the header even marks many of these functions as being used there.
- GCC target backends integrate through scheduler hooks for target context management, speculation classification, scheduling flags, and “cannot copy insn” decisions.
- CFG hook registration replaces basic-block creation behavior so scheduler-driven CFG edits automatically extend region-local metadata and initialization flows.
- Loop pipelining support integrates with GCC’s loop optimizer, recorded exits, loop fathers/latches, and region construction logic, so this file sits at the boundary between scheduling and loop-structure management.
- Recovery-block creation and bookkeeping support connect selective scheduling to speculative execution recovery paths and dominance maintenance.

## Risks
- The file is stateful and mutation-heavy. Many helpers assume global scheduler tables, loop state, LUID mappings, dominators, and pools are already synchronized; if one update path misses a side effect, later scheduling decisions can silently go wrong.
- Memory ownership is manual across regsets, bitmaps, vectors, hashtables, DFA states, dependency contexts, target contexts, list nodes, and temporary insns. Leaks, double frees, or stale pointers are plausible maintenance hazards.
- CFG rewriting is especially delicate because scheduler metadata must stay consistent with GCC CFG state, region numbering, topological order, loop latches, and dominators across block splits, merges, empty-block removal, and edge redirection.
- Selective scheduling legality depends on subtle invariants around speculation, transformed-insn caches, liveness-derived target availability, and dependence context reuse. These invariants are spread across many helpers rather than enforced in one place.
- Pipelining of outer loops introduces alternate successor semantics, deferred preheader handling, and region construction rules that differ from the non-pipelined case, increasing the chance of corner-case regressions.

## Test/Build Signals
- This file is guarded by `#ifdef INSN_SCHEDULING`, so builds that enable GCC instruction scheduling must compile and link it cleanly against scheduler, loop, and CFG internals.
- Numerous `gcc_assert` checks show that checking builds are expected to catch invalid fence state, broken region numbering, incorrect loop relationships, unreturned pool objects, and CFG inconsistencies.
- Selective scheduling, speculative motion, bookkeeping generation, recovery blocks, and outer-loop pipelining are the main runtime features that exercise this implementation; regressions are likely to surface in GCC scheduler and loop-pipelining tests rather than in isolated unit tests.
- The presence of compatibility wrappers around target hooks, pool allocators, and CFG hooks indicates that bootstrap and multi-target test coverage matter: this file must work across targets with different scheduling hook support levels.
