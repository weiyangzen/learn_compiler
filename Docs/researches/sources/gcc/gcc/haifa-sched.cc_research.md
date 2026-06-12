# Research: sources/gcc/gcc/haifa-sched.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e54d38df6a51_0001: lines 1-8834
- chunk_3ccd6d867802_0002: lines 8835-9294

## Synthesized Findings

### chunk_e54d38df6a51_0001 lines 1-8834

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


### chunk_3ccd6d867802_0002 lines 8835-9294

# Chunk Research: chunk_3ccd6d867802_0002

Source path: `sources/gcc/gcc/haifa-sched.cc`
Line range: 8835-9294

## Overview

This chunk is the final `INSN_SCHEDULING` portion of `haifa-sched.cc`. It defines support routines for Haifa scheduler CFG repair after moving control-flow instructions, dependency and priority maintenance for speculative recovery code, logical UID and `haifa_insn_data` lifecycle management, generic block creation/splitting hooks, new instruction emission, and dispatch-aware ready-list removal.

Several functions are local helpers used by earlier scheduling and speculation code in the same file. Others are exported through `sched-int.h` and shared with selective scheduling or target backends.

## APIs

Private helpers defined in this chunk:

- `fix_jump_move(rtx_insn *jump)`: repairs `BB_END` ownership after moving a control-flow instruction, for EBB scheduling or branchy speculation checks.
- `move_block_after_check(rtx_insn *jump)`: repairs CFG block order and successor vectors when a moved jump crosses blocks after a speculation check.
- `move_succs(vec<edge, va_gc> **succsp, basic_block to)`: transfers a successor edge vector to a block and rewrites each edge source.
- `sched_remove_insn(rtx_insn *insn)`: removes a scheduler-tracked instruction from dependency lists, queue state, frontend bookkeeping, and the RTL stream.
- `clear_priorities(rtx_insn *insn, rtx_vec_t *roots_ptr)`: recursively invalidates priorities of producer instructions reachable through backward dependency lists and records recomputation roots.
- `calc_priorities(const rtx_vec_t &roots)`: recomputes priorities by invoking `priority()` on each root.
- `add_jump_dependencies(rtx_insn *insn, rtx_insn *jump)`: adds anti-dependencies from recovery-block instructions to the recovery jump when those instructions have no forward dependencies.
- `extend_h_i_d()`, `init_h_i_d(rtx_insn *)`, `haifa_init_insn(rtx_insn *)`, and `haifa_init_only_bb(basic_block, basic_block)`: internal initialization helpers for per-insn and per-block scheduler state.
- `ready_remove_first_dispatch(struct ready_list *ready)`: selects and removes a ready instruction that satisfies target dispatch constraints when possible.

Externally visible scheduler APIs defined here:

- `sched_extend_luids()`, `sched_init_insn_luid(rtx_insn *)`, `sched_init_luids(const bb_vec_t &)`, `sched_finish_luids()`, and `insn_luid(rtx_insn *)`: maintain and expose the `INSN_UID` to logical UID mapping.
- `sched_extend_target()`: calls the target hook `targetm.sched.h_i_d_extended` when present.
- `haifa_init_h_i_d(const bb_vec_t &)`, `haifa_finish_h_i_d()`: initialize and release global `h_i_d` scheduler data.
- `sched_split_block_1(basic_block, rtx)` and `sched_create_empty_bb_1(basic_block)`: generic implementations installed into scheduler hook variables during Haifa scheduler initialization.
- `sched_emit_insn(rtx pat)`: emits a new instruction before the first unscheduled instruction and integrates it into active scheduler state.
- `number_in_ready()` and `get_ready_element(int)`: expose the current global ready-list size and indexed elements, used by target tuning code.

## Control Flow

`fix_jump_move` derives three blocks from the moved jump: the block containing the instruction before the jump, the jump's current block, and the jump block's lexical successor. It asserts the move is legal for EBB scheduling or a branchy speculation check, updates the old and next block end markers depending on whether the relevant blocks contain real instructions, truncates the predecessor block at `PREV_INSN(jump)`, and refreshes instruction-to-basic-block mappings for `jump_bb_next`.

`move_block_after_check` is a stronger CFG repair path for inter-block movement. It updates instruction block ownership for `jump_bb`, asserts either the moved jump or the end of the following block is a speculation check, physically unlinks `jump_bb_next` and relinks it after `bb`, rotates successor vectors among `bb`, `jump_bb`, and `jump_bb_next`, marks dataflow solutions dirty, and notifies the scheduler frontend through `common_sched_info->fix_recovery_cfg`.

`move_succs` is a simple transfer routine: it requires the destination block to have no current successor vector, assigns the vector, rewrites `edge::src` for each edge, then clears the source pointer.

`clear_priorities` walks `SD_LIST_BACK` dependencies from a changed instruction toward producers. For each producer with nonnegative priority status, it marks that producer's priority invalid and recurses. If no contributing dependency made this instruction non-root, the original `insn` is pushed into the root vector for later recomputation. `calc_priorities` then iterates those roots and relies on `priority()` to lazily reinitialize the cleared subgraph.

`add_jump_dependencies` starts just after the basic-block note passed as `insn`, scans forward until `jump`, and for each intermediate instruction with an empty forward dependency list adds a `REG_DEP_ANTI` dependency from that instruction to the jump. It then asserts the jump has backward dependencies.

The LUID and HID initialization path is linear. Full-function initialization calls `sched_extend_luids`, assigns LUIDs over every instruction in each basic block, extends target and `h_i_d` storage, then initializes each eligible entry. New-instruction initialization repeats the necessary extension and defaulting steps for one instruction, initializes scheduler dependency lists and caches when the new instruction belongs to the current scheduling region, and initializes register-pressure data if pressure tracking is enabled.

`sched_emit_insn` emits RTL before `first_nonscheduled_insn()`, initializes scheduler state for the new instruction, optionally calls `current_sched_info->add_remove_insn`, marks the instruction ready through `begin_schedule_ready`, appends it to `scheduled_insns`, and makes it `last_scheduled_insn`.

`ready_remove_first_dispatch` first accepts the top ready element if dispatch is irrelevant or it already fits. Otherwise it scans later ready entries for an active instruction accepted by the target hook with `FITS_DISPATCH_WINDOW`. If none fits, it asks the target hook whether a dispatch violation should be accepted; if so, it removes the first entry. As a final preference before falling back, it scans for a compare instruction via `IS_CMP`.

## State

This chunk mutates several global or shared scheduler structures:

- Basic-block metadata: `BB_END`, block links via `unlink_block`/`link_block`, block successor vectors, and instruction block mappings through `update_bb_for_insn` and `df_insn_change_bb` in callers.
- Dataflow state: `move_block_after_check` marks DF solutions dirty after successor and block-order repair.
- Dependency state: `sched_remove_insn` calls `sd_finish_insn`; `add_jump_dependencies` creates new `REG_DEP_ANTI` dependencies; priority invalidation traverses scheduler dependency lists.
- LUID state: `sched_luids` is grown to `get_max_uid() + 1`, `sched_max_luid` is incremented by each instruction or non-instruction LUID width, and `sched_finish_luids` releases the vector and resets `sched_max_luid` to `1`.
- Haifa per-insn data: `h_i_d` is grown by UID and initialized for instructions whose LUID is positive. Defaults include `INSN_COST = -1`, `QUEUE_INDEX = QUEUE_NOWHERE`, tick fields set to `INVALID_TICK`, `TODO_SPEC = HARD_DEP`, and both auto-prefetch multipass statuses set to `AUTOPREF_MULTIPASS_DATA_UNINITIALIZED`.
- Register-pressure data: `haifa_finish_h_i_d` frees `max_reg_pressure`, `reg_pressure`, and per-insn `reg_use_list`/`reg_set_list` chains before releasing `h_i_d`.
- Ready/scheduled state: `sched_emit_insn` appends to `scheduled_insns` and updates `last_scheduled_insn`; ready-list introspection functions read the global `ready`.

`extend_h_i_d` grows `h_i_d` to `3U * get_max_uid() / 2` only when current capacity cannot reserve the missing UID range, and invokes target extension only after actual growth. `haifa_init_insn` also calls `sched_extend_target` before `extend_h_i_d`, so target-side extension may be invoked even when `h_i_d` does not grow.

## Dependencies

This chunk depends heavily on GCC scheduler, RTL, CFG, and target hook APIs:

- RTL navigation and predicates: `rtx_insn`, `PREV_INSN`, `NEXT_INSN`, `INSN_P`, `JUMP_P`, `LABEL_P`, `BARRIER_P`, `INSN_CODE`, `active_insn_p`, `control_flow_insn_p`, and `emit_insn_before`.
- CFG primitives and block fields: `basic_block`, `BLOCK_FOR_INSN`, `BB_HEAD`, `BB_END`, `NOTE_INSN_BASIC_BLOCK_P`, `split_block`, `create_empty_bb`, `unlink_block`, `link_block`, `update_bb_for_insn`, and successor edge iteration.
- Dataflow and dependency APIs: `df_mark_solutions_dirty`, `sd_finish_insn`, `sd_init_insn`, `sd_add_dep`, `dep_list_size`, `sd_lists_empty_p`, `FOR_EACH_DEP`, `init_dep`, `contributes_to_priority_p`, `extend_dependency_caches`, and `sched_deps_init`.
- Scheduler globals and hooks: `common_sched_info`, `current_sched_info`, `targetm.sched`, `sched_pressure`, `adding_bb_to_current_region_p`, `scheduled_insns`, global `ready`, and hook variables `sched_init_only_bb`, `sched_split_block`, and `sched_create_empty_bb`.
- Export declarations in `sched-int.h` make the LUID/HID lifecycle, generic block helpers, `sched_emit_insn`, and ready-list accessors visible to other scheduler modules and target tuning files.

Important visible callers outside this chunk include the move path that calls `fix_jump_move` and `move_block_after_check`, speculative recovery generation that calls `clear_priorities`, `calc_priorities`, `haifa_init_insn`, `sched_remove_insn`, and `add_jump_dependencies`, scheduler initialization/finalization that calls the LUID/HID functions, and `choose_ready` which calls `ready_remove_first_dispatch` when target dispatch scheduling is enabled.

## Risks

- CFG repair is order-sensitive. Incorrect `BB_END` updates or successor-vector rotation in `fix_jump_move`/`move_block_after_check` can leave RTL order, CFG block order, and edge sources inconsistent.
- `move_succs` assumes `to->succs == 0`; callers must clear or preserve vectors exactly as done in `move_block_after_check`.
- `move_block_after_check` calls `common_sched_info->fix_recovery_cfg` without a null check, so the active scheduler frontend must provide this hook whenever this path is reachable.
- `sched_remove_insn` calls `current_sched_info->add_remove_insn(insn, 1)` unconditionally, unlike `sched_emit_insn`, which checks the hook for null before adding. The current scheduler info must therefore provide the removal hook for this path.
- `clear_priorities` is recursive over dependency chains and assumes it is not invoked for already scheduled instructions. Long or unexpected dependency cycles would make priority invalidation fragile, although scheduler dependency invariants should prevent that.
- `add_jump_dependencies` uses an unbounded `do while (1)` scan that stops only when it reaches `jump`; malformed recovery-block layout would hang or walk beyond the intended block.
- `init_h_i_d` only initializes entries with positive LUIDs. Non-insns assigned LUID `0` or `-1` keep zero-cleared fields, so later code must not assume full instruction defaults for them.
- `haifa_finish_h_i_d` frees owned pointer fields but does not individually null them before releasing `h_i_d`; callers must not access HID entries after scheduler finish.
- `ready_remove_first_dispatch` relies on target hook side effects and semantics for `IS_DISPATCH_ON`, `FITS_DISPATCH_WINDOW`, `DISPATCH_VIOLATION`, and `IS_CMP`. A backend hook with stateful or inconsistent answers can change scheduling order in non-obvious ways.

## Unresolved Cross-Chunk References

- The exact RTL list manipulation that precedes `fix_jump_move` is in an earlier chunk around the instruction move routine; this chunk only repairs metadata after that physical move has happened.
- Definitions and invariants for speculation checks such as `IS_SPECULATION_CHECK_P`, `IS_SPECULATION_BRANCHY_CHECK_P`, recovery-block creation, and `fix_recovery_cfg` are outside this range.
- The `priority()` implementation, `contributes_to_priority_p()`, dependency-list representation, and scheduler dependency invariants are defined earlier or in other scheduler files.
- The allocation and meaning of register-pressure lists freed by `haifa_finish_h_i_d` are outside this chunk.
- Target hook behavior for `targetm.sched.dispatch` and `targetm.sched.h_i_d_extended` is target-specific and not resolved in this file section.
- The lifecycle entry points `haifa_sched_init` and `haifa_sched_finish`, which install and later clear hooks backed by this chunk, are outside the requested line range.

