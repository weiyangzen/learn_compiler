# Research: sources/gcc/gcc/sched-ebb.cc

## Purpose
This file implements extended basic block scheduling for GCC’s RTL Haifa scheduler. It defines the EBB-specific scheduling policy, computes or reuses dependencies for a contiguous region of basic blocks, adds extra safety edges for risky instructions, and drives scheduling across straight-line hot paths.

## Important APIs/Data Structures
- EBB-global state:
  - `rgn_n_insns`
  - `sched_rgn_n_insns`
  - `dont_calc_deps`
  - `last_bb`
- Scheduler callbacks and support routines:
  - `init_ready_list`
  - `begin_schedule_ready`
  - `schedule_more_p`
  - `ebb_print_insn`
  - `rank`
  - `ebb_contributes_to_priority`
  - `begin_move_insn`
  - `ebb_add_remove_insn`
  - `ebb_add_block`
  - `advance_target_bb`
  - `ebb_fix_recovery_cfg`
- Dependency helpers:
  - `ebb_compute_jump_reg_dependencies`
  - `earliest_block_with_similiar_load`
  - `add_deps_for_risky_insns`
  - `debug_ebb_dependencies`
- Main entrypoints:
  - `schedule_ebb`
  - `schedule_ebbs_init`
  - `schedule_ebbs_finish`
  - `schedule_ebbs`
- Integration structs:
  - `ebb_common_sched_info`
  - `ebb_sched_deps_info`
  - `ebb_sched_info`

## Control Flow
1. `schedule_ebbs_init` copies common Haifa scheduler info, installs EBB-specific hooks, computes basic-block mappings, and initializes `dont_calc_deps`.
2. `schedule_ebbs` walks CFG basic blocks, extends an EBB forward across fallthrough successors while branch probability and scheduling flags permit, then calls `schedule_ebb`.
3. `schedule_ebb` normalizes away notes/debug labels at the boundaries, determines first/last blocks, and skips empty regions.
4. Unless `dont_calc_deps` marks the block as already analyzed, it runs:
   - `init_deps_global`
   - `init_deps`
   - `sched_analyze`
   - `add_deps_for_risky_insns`
   - optional target dependency hook
   - `finish_deps_global`
5. It then sets instruction priorities, removes notes, extends the ready list, and invokes `schedule_block`.
6. After scheduling it frees ready-list storage, validates scheduled-insn counts, frees dependency graphs with `sched_free_deps`, and cleans up unreachable tail blocks if scheduling changed CFG shape.
7. `schedule_ebbs_finish` releases `dont_calc_deps`, repositions prologue/epilogue notes after reload, and shuts down Haifa scheduler state.

## Dependencies
- Includes CFG, RTL, profile, and scheduler headers: `cfghooks.h`, `cfgrtl.h`, `cfgbuild.h`, `df.h`, `profile.h`, `sched-int.h`, `insn-attr.h`.
- Delegates dependency construction to `sched-deps.cc` via `init_deps_global`, `sched_analyze`, `free_deps`, and `sched_free_deps`.
- Uses branch probabilities and tracer parameters to decide how far to extend an EBB.
- Consults target hooks such as `targetm.sched.dependencies_evaluation_hook`.

## Integration Points
- Provides the EBB variant of the generic scheduler interface through `ebb_sched_info` and `ebb_sched_deps_info`.
- Feeds `schedule_block` with an EBB-specific ready list and movement rules.
- Adds scheduler-only safety constraints for risky loads/traps and speculative-load handling based on instruction classification.
- Interacts with CFG mutation helpers like `split_edge`, `create_basic_block`, and recovery-block handling when scheduling moves control-flow instructions.

## Risks
- Region scheduling spans multiple blocks, so mistakes here can corrupt both dependence assumptions and CFG bookkeeping rather than only local instruction order.
- `begin_move_insn` contains delicate logic for splitting edges or creating new blocks when moving terminal jumps; that path is correctness-sensitive and easy to regress.
- `add_deps_for_risky_insns` overlays extra control/anti dependencies on top of the generic dependency graph, so mismatches with speculation flags or instruction classification can overconstrain or underconstrain scheduling.
- `dont_calc_deps` assumes only recovery blocks reuse dependencies; violating that assumption would produce stale graphs.

## Test/Build Signals
- No local selftests are present; confidence comes from scheduler regression tests, GCC bootstrap, and target-specific scheduling behavior.
- The file emits detailed scheduler dumps at higher verbosity, including EBB dependency dumps, which are useful investigation signals for regressions.
- Internal assertions check scheduled-insn counts, dependency-pool cleanup, CFG invariants around fallthrough and unreachable tail blocks, and movement restrictions across block boundaries.
