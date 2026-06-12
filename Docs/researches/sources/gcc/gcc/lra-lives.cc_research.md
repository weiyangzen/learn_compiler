# Research: sources/gcc/gcc/lra-lives.cc

## Purpose
This file computes pseudo live ranges and related liveness metadata for LRA. It is responsible for building ordered live intervals, recording hard-register conflicts, maintaining `REG_DEAD` and `REG_UNUSED` notes, deriving reload pseudo hard-register preferences, and refreshing global block-boundary liveness when local transformations make prior DF information stale.

## Important APIs/Data Structures
- Global outputs:
  - `int lra_live_max_point`
  - `int *lra_point_freq`
  - `int lra_hard_reg_usage[FIRST_PSEUDO_REGISTER]`
  - `int lra_live_range_iter`
- Local liveness state:
  - `sparseset pseudos_live`
  - `pseudos_live_through_calls`
  - `pseudos_live_through_setjumps`
  - `start_living`, `start_dying`, `unused_set`, `dead_set`
  - `HARD_REG_SET hard_regs_live`
- Allocation and interval helpers:
  - `lra_live_range_pool`
  - `create_live_range`
  - `lra_copy_live_range_list`
  - `lra_merge_live_ranges`
  - `lra_intersected_live_ranges_p`
  - `lra_reset_live_range_list`
- Basic-block solver data:
  - `class bb_data_pseudos` with `killed_pseudos` and `gen_pseudos`
  - `all_blocks`, `all_hard_regs_bitmap`
  - solver hooks `live_trans_fun`, `live_con_fun_0`, `live_con_fun_n`
- Main exported entry points:
  - `lra_create_live_ranges(bool all_p, bool dead_insn_p)`
  - `lra_complete_live_ranges()`
  - `lra_clear_live_ranges()`
  - `lra_live_ranges_init()`
  - `lra_live_ranges_finish()`
  - debug printers for live ranges
  - `lra_setup_reload_pseudo_preferenced_hard_reg(...)`

## Control Flow
The core worker is `lra_create_live_ranges_1`. It initializes per-register state, allocates sparsesets, then scans basic blocks in inverted reverse postorder. Each block is processed backward by `process_bb_lives`, which updates current live pseudo/hard-register sets, extends or creates pseudo live ranges via `update_pseudo_point`, records conflicts, handles call/setjmp effects, derives copy relationships and reload pseudo preferences, updates note accuracy, and can remove trivially dead insns.

If block-entry pseudo liveness changes relative to the existing DF info, the file reruns a global backward dataflow solve using `df_simple_dataflow` and the `bb_data_pseudos` transfer/confluence functions. Because changed border liveness can invalidate earlier conflict and range information, the public `lra_create_live_ranges` wrapper performs a second full rebuild without dead-insn deletion when the first pass observed live-info changes.

After local/global liveness is stable, the file compresses program points with `remove_some_program_points_and_update_live_ranges` to reduce interval density and downstream complexity. `lra_complete_live_ranges` uses this machinery on demand when earlier passes only computed memory-pseudo information and a later pass now needs full assignment-quality data.

## Dependencies
- DF framework for live-in/live-out bitmaps and generic dataflow solving.
- CFG utilities: basic-block iteration, RPO computation, EH/abnormal edge queries.
- LRA recognition data from `lra-int.h`, including operand types, early-clobber metadata, hard-reg lists, and per-insn chosen alternatives.
- IRA/register-allocation state such as `reg_renumber`, `eliminable_regset`, hard-reg mode helpers, and register frequency data.
- ABI helpers from `function-abi.h` to mark conflicts for call-clobbered registers and setjmp/nonlocal-goto paths.

## Integration Points
- Supplies `lra_reg_info[].live_ranges`, `conflict_hard_regs`, `biggest_mode`, `copies`, and preferred hard-register hints used by assignment, spilling, coalescing, and rematerialization.
- Cooperates with spill-to-hard-register support via `hard_regs_spilled_into`, ensuring block-boundary liveness includes those hard regs when necessary.
- Dead-insn deletion can trigger pseudo substitution in debug insns and updates to insn-regno info, feeding later LRA subpasses cleaner RTL.
- Slot reuse logic in `lra-spills.cc` and emergency frame-pointer spill handling in `lra-eliminations.cc` depend on these ranges being accurate.

## Risks
- Correctness depends on ordered, non-overlapping range maintenance. Slot sharing and conflict testing assume those invariants.
- The file uses local backward scanning plus selective global DF recomputation; if a transformation changes CFG rather than just block-border liveness, these assumptions would be too weak.
- Handling of subregs and partially-defined multiword pseudos is intentionally conservative; missing a hard-register overlap or call-clobber case could produce incorrect allocations.
- Dead-insn deletion is intertwined with debug-info maintenance. If substitution or invalidation is incomplete, debug RTL can retain stale pseudos.

## Test/Build Signals
- Timevar instrumentation: `TV_LRA_CREATE_LIVE_RANGES`.
- Dump output includes:
  - `"********** Pseudo live ranges #N: **********"`
  - per-BB live analysis traces
  - updated global pseudo liveness
  - live-range compression statistics
  - final range listings
- Debug helpers: `lra_debug_live_range_list`, `lra_debug_pseudo_live_ranges`, `lra_debug_live_ranges`.
- Numerous assertions validate interval ordering, program-point compression, and consistency between sparse live sets and DF bitmaps.
