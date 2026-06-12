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
