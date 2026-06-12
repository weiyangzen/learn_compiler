# Chunk Research: chunk_e54d38df6a51_0001

Source path: `sources/gcc/gcc/haifa-sched.cc`
Line range: 1-8834

## Scope

This chunk covers almost all of GCC's generic Haifa instruction scheduler implementation, ending just before the helper that follows `restore_bb_notes`. It includes global scheduler state, instruction priority calculation, ready/queue management, register-pressure heuristics, DFA multipass issue selection, delay-slot backtracking, the main `schedule_block` loop, scheduler initialization/finalization, and most speculative recovery-block construction. The final CFG repair helpers and some LUID/HID utility functions continue after this chunk.

## Public and Cross-File APIs Visible Here

- `initialize_live_range_shrinkage` and `finish_live_range_shrinkage` toggle a global mode that forces weighted register-pressure scheduling.
- `set_modulo_params`, `record_delay_slot_pair`, `discard_delay_pairs_above`, `free_delay_pairs`, `real_insn_for_shadow`, and `add_delay_dependencies` expose support for modulo scheduling and split delay-slot/shadow insns.
- `haifa_classify_insn` classifies RTL patterns for speculative motion risk by delegating to recursive RTL walkers.
- `insn_sched_cost`, `dep_cost_1`, `dep_cost`, `increase_insn_priority`, `dep_list_size`, `set_priorities`, `try_ready`, `schedule_block`, `advance_state`, and `max_issue` are core scheduler services used by scheduler front ends or target hooks.
- Note/CFG utilities include `concat_note_lists`, `remove_notes`, `restore_other_notes`, `reemit_notes`, `get_ebb_head_tail`, `no_real_insns_p`, `unlink_bb_notes`, and `sched_create_recovery_block` / `sched_create_recovery_edges`.
- Scheduler lifecycle APIs include `setup_sched_dump`, `sched_init`, `haifa_sched_init`, `haifa_sched_finish`, `sched_finish`, `sched_extend_ready_list`, `sched_finish_ready_list`, `sched_init_region_reg_pressure_info`, `sched_setup_bb_reg_pressure_info`, and `free_global_sched_pressure_data`.
- Speculation APIs include `sched_speculate_insn`; the internal `haifa_speculate_insn`, `generate_recovery_code`, `begin_speculative_block`, `add_to_speculative_block`, `create_check_block_twin`, and `fix_recovery_deps` implement the visible behavior.

## Main Control Flow

The scheduler is a forward list scheduler over a dependence graph. A scheduling front end sets `current_sched_info` and block boundaries (`prev_head`, `next_tail`), computes dependencies elsewhere, then calls `set_priorities` and `schedule_block`.

`schedule_block` initializes DFA state, ready/queue structures, target hooks, register-pressure models, note restoration, clock state, and backtracking state. It repeatedly advances cycles, transfers queued instructions to the ready list, prunes unschedulable ready instructions back into the queue, sorts ready instructions, asks target hooks to reorder or validate them, chooses an instruction, optionally generates speculation recovery code, updates DFA/resource accounting, resolves dependencies, and appends the chosen instruction to `scheduled_insns`. On success, `commit_schedule` physically reorders the RTL stream using that vector.

`schedule_insn` is the main dependency transition point. It verifies hard dependencies are resolved, updates register-pressure state, resets affected debug bind insns, marks the instruction scheduled, updates the pressure model, fixes its tick, handles predication clobbers, resolves forward dependencies with `sd_resolve_dep`, calls `try_ready` for consumers, and handles speculation-branchy checks by fixing recovery dependencies.

Ready-list ranking is layered. Debug insns are pulled out early. Real insns are ranked by live-range shrinkage mode, schedule groups, register pressure plus delay, exact tick pressure tie-breaks, backtracking pressure, critical path priority, auto-prefetch ordering, speculative weakness, front-end ranking hook, relationship to the last scheduled insn, model order, dependence count, instruction cost, and finally LUID/original order.

DFA multipass issue selection uses `choose_ready` and `max_issue`. `max_issue` searches among a limited ready-list prefix using `choice_stack`, `ready_try`, target first-cycle multipass hooks, and the automaton state to find a bundle that can issue in the current cycle while respecting privileged ready-list positions and a maximum try budget.

Delay-slot/shadow handling can save backtrack points before scheduling a real insn that has a delayed shadow. If an exact-tick shadow cannot be scheduled in time, `verify_shadows`, `unschedule_insns_until`, and `restore_last_backtrack_point` rewind scheduler state, restore pattern replacements, reconstitute ready/queue entries, and retry with the failed real insn delayed.

Speculative scheduling is integrated through `TODO_SPEC`, `DONE_SPEC`, `CHECK_SPEC`, `ORIG_PAT`, and dependence statuses. `try_ready` recomputes the speculative action required for an insn, asks the target to speculate or generate a new pattern, and then queues it. When the selected insn is speculative, `generate_recovery_code` creates simple or branchy checks and recovery twins as needed, updates dependencies, splits blocks, creates recovery edges, and recomputes affected priorities.

## State and Data Structures

- Global scheduling clocks and queues: `clock_var`, `last_clock_var`, `cycle_issued_insns`, `insn_queue`, `q_ptr`, `q_size`, `ready`, `readyp`, `ready_try`, `scheduled_insns`.
- Per-insn Haifa data is accessed through HID-backed macros such as `INSN_TICK`, `INSN_EXACT_TICK`, `INSN_TICK_ESTIMATE`, `INTER_TICK`, `QUEUE_INDEX`, `INSN_COST`, `SHADOW_P`, `FEEDS_BACKTRACK_INSN`, and `MUST_RECOMPUTE_SPEC_P`.
- Speculation and recovery state includes `spec_info`, `spec_info_var`, recovery-block flags, counters for begin/be-in data/control speculation, `before_recovery`, `after_recovery`, and `adding_bb_to_current_region_p`.
- Register pressure state includes `sched_pressure`, `sched_regno_pressure_class`, `curr_reg_pressure`, `saved_reg_pressure`, `curr_reg_live`, `saved_reg_live`, `region_ref_regs`, `tmp_bitmap`, `sched_class_regs_num`, `call_saved_regs_num`, and `fixed_regs_num`.
- The pressure model uses `model_schedule`, `model_worklist`, `model_insns`, `model_num_insns`, `model_curr_point`, `model_before_pressure`, and `model_next_priority` to build a pressure-minimizing model schedule and then derive excess-pressure costs for the real ready list.
- Delay-slot state uses `delay_pair`, `delay_htab`, `delay_htab_i2`, modulo scheduling globals, and `backtrack_queue` entries of `haifa_saved_data`.
- Pattern replacement state is held in `next_cycle_replace_deps`, `next_cycle_apply`, and per-backtrack saved replacement vectors.
- Note preservation state uses `note_list` and `bb_header`.

## Dependencies and Integration Points

This file depends heavily on GCC RTL, CFG, dataflow, IRA, target scheduling hooks, and scheduler dependence APIs. Important external facilities visible in this chunk include:

- RTL primitives and predicates such as `rtx_insn`, `PATTERN`, `SET`, `MEM`, `COND_EXEC`, `DEBUG_INSN_P`, `JUMP_P`, `emit_insn_before`, `emit_jump_insn_after`, `validate_change`, `recog_memoized`, and `df_insn_change_bb`.
- Dependence APIs from scheduler internals: `sd_iterator_*`, `sd_add_dep`, `sd_delete_dep`, `sd_resolve_dep`, `sd_unresolve_dep`, `sd_copy_back_deps`, `add_dependence`, `sched_deps_init`, and `sched_deps_finish`.
- DFA/automaton APIs such as `dfa_start`, `dfa_finish`, `state_size`, `state_reset`, `state_transition`, `state_dead_lock_p`, and target DFA hooks.
- IRA/register-pressure data such as `ira_pressure_classes`, `ira_class_hard_regs`, `ira_reg_class_max_nregs`, `ira_memory_move_cost`, `reg_allocno_class`, `regstat_*`, and ABI clobber information.
- CFG/block operations such as `create_basic_block`, `sched_split_block`, `sched_create_empty_bb`, `redirect_edge_succ`, `make_edge`, `make_single_succ_edge`, `block_label`, `BB_HEAD`, `BB_END`, dominator updates, loop insertion, and partition/crossing-edge handling.
- The scheduler front-end contract is through `current_sched_info` and `common_sched_info`, including hooks for ready-list initialization, scheduling termination, printing, ranking, new-ready decisions, block advancement, state save/restore, can-schedule decisions, begin-move/begin-schedule callbacks, and queue-empty expectations.
- Target-specific behavior enters through many `targetm.sched.*` hooks, especially issue rate, DFA cycle hooks, target reorder/reorder2, variable issue, dispatch, speculation, recovery block needs, generated checks, priority/cost adjustment, multipass scheduling callbacks, and global init/finish hooks.

## Risks and Invariants

- Most scheduler state is global and mutable. Correctness relies on strict lifecycle order: `sched_init`/`haifa_sched_init`, ready-list extension, dependency setup, block scheduling, and finish routines must match.
- `QUEUE_INDEX` is a central state machine with sentinel values for scheduled/nowhere/ready and nonnegative queue slots. Many assertions assume transitions happen only through ready/queue helpers.
- Backtracking is stateful and fragile: it copies ready lists, queues, DFA state, front-end/backend contexts, exact ticks, and pattern replacements. Missed state in `haifa_saved_data` would cause incorrect rewinds.
- Pattern mutation via predication, speculative forms, and replacement dependencies must invalidate cached costs, ticks, DFA caches, and auto-prefetch data. The code calls `update_insn_after_change`, but any new HID fields introduced elsewhere would need similar invalidation.
- Debug insns are special-cased repeatedly. They may be ready despite unresolved dependencies, and debug bind insns can be reset to unknown locations when movement invalidates their expressions.
- Register pressure calculations assume pressure-class maps, live bitmaps, and per-insn pressure data are initialized. Interblock motion can leave stale `df_get_live_in` data, and the model code explicitly compensates in some cases.
- Ready-list truncation before reload and early queue removal are heuristic. They trade compile-time and resource modeling accuracy against scheduling freedom.
- Speculative recovery modifies CFG while scheduling. It creates new basic blocks, labels, jumps, barriers, edges, dependencies, and LUID/HID data; any mismatch between CFG updates and dependence updates risks invalid RTL or wrong control flow.
- Recovery edge probabilities are intentionally approximate (`very_unlikely`) and marked by TODO as not using the actual computed speculation probability.
- The auto-prefetch model is explicitly heuristic and only handles base-plus-constant addressing for loads/stores or parallel memory ops with a shared base.
- Several comments marked `???` document uncertain behavior around priority for ignored deps, tick handling for prematurely scheduled insns, basic-block boundary cycle assumptions, recovery dependence types, and output dependency treatment for simple checks.

## Unresolved Cross-Chunk References

- The chunk ends at line 8834, immediately before a helper section. Functions declared or referenced here but defined after this range include `fix_jump_move`, `move_block_after_check`, `move_succs`, `sched_remove_insn`, `clear_priorities`, `calc_priorities`, `add_jump_dependencies`, LUID/HID extension and initialization helpers, generic block split/create helpers, `haifa_init_insn`, `haifa_init_only_bb`, `ready_remove_first_dispatch`, and ready-count accessors.
- `current_sched_info`, `common_sched_info`, `sched_deps_info`, `spec_info_t`, dependence flags, HID fields, and macros such as `TODO_SPEC`, `DONE_SPEC`, `CHECK_SPEC`, `RECOVERY_BLOCK`, `ORIG_PAT`, and `PREDICATED_PAT` are defined in scheduler headers and other GCC scheduler source files.
- The actual normal scheduling pass entry point is outside this file, noted in the prologue as `sched-rgn.cc`; selective scheduling interactions are mentioned but implemented elsewhere.
- Memory dependence construction and `find_modifiable_mems` are external to this chunk, even though `schedule_block` uses their result.
- Target hook semantics are mostly external. This chunk assumes backends provide coherent DFA reservations, speculation checks, multipass callbacks, dispatch behavior, cost adjustments, and generated jump/check RTL.
- The final per-file report should merge this chunk with the remaining tail of `haifa-sched.cc`, especially the CFG movement helpers and HID/LUID initialization code that complete several control paths started here.
