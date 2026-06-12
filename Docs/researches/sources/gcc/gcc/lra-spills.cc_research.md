# Research: sources/gcc/gcc/lra-spills.cc

## Purpose
This file handles the spill phase that converts unassigned pseudos into either stack memory slots or alternative spill hard registers, then rewrites RTL accordingly. It also performs the final pseudo-to-hard-register materialization cleanup once LRA is done, removing temporary clobbers, simplifying subregs, and deleting useless moves or obsolete debug insns.

## Important APIs/Data Structures
- Spill bookkeeping:
  - `spill_hard_reg[]`: pseudo-to-hard-register spill mapping for targets that support register-class-changing spills.
  - `struct pseudo_slot`: per-pseudo slot assignment, list links for shared slots, and final spill MEM.
  - `class slot`: shared spill container with owning regno, optional `hard_regno`, alignment, size, MEM, and merged live ranges.
  - `slots[]`, `slots_num`, `pseudo_slots[]`, `regs_num`
- Slot assignment helpers:
  - `assign_spill_hard_regs`
  - `assign_stack_slot_num_and_sort_pseudos`
  - `add_pseudo_to_slot`
  - `assign_mem_slot`
  - `lra_recompute_slots_live_ranges`
- RTL rewriting:
  - `remove_pseudos`
  - `spill_pseudos`
  - `alter_subregs`
- Exported entry points:
  - `lra_need_for_scratch_reg_p()`
  - `lra_need_for_spills_p()`
  - `lra_spill()`
  - `lra_recompute_slots_live_ranges()`
  - `lra_final_code_change()`

## Control Flow
`lra_spill` is the main spill driver. It collects all pseudos with references but no hard-register assignment, excluding former scratch pseudos from memory spilling. It sorts candidates by frequency, tries `assign_spill_hard_regs` first for targets that profitably spill into other hard-register classes, then assigns stack slots to the rest using live-range nonintersection and size/alignment compatibility. Stack-slot numbering is chosen to improve addressing quality, including separate treatment of constant-sized versus polynomial-sized slots.

Once locations exist, `spill_pseudos` scans affected insns and recursively rewrites spilled pseudos in patterns, function-usage lists, and relevant CFA/frame notes using `remove_pseudos`. Rewritten insns are pushed back onto the LRA processing stack and usually reset to unknown alternatives so constraints will be reconsidered. If spilling forces frame-pointer elimination to become impossible, `lra_spill` invokes `lra_update_fp2sp_elimination`, assigns slots for the additional newly spilled pseudos, and ensures stack alignment is materialized before offsets are reused.

`lra_final_code_change` runs at the end of LRA. It patches surviving pseudo RTX numbers to their assigned hard regs, removes marker and temporary clobber insns, deletes redundant pseudo self-moves, cleans or drops debug insns that still mention removed pseudos, applies `alter_subreg` to hard-reg subregs, and removes any newly exposed redundant moves.

## Dependencies
- Live-range infrastructure from `lra-lives.cc` for conflict checks, merged slot ranges, and point-based spill-hard-reg reservation.
- Elimination support from `lra-eliminations.cc`, especially `lra_eliminate_regs_1` for rewriting spill MEM addresses and `lra_update_fp2sp_elimination` for late frame-pointer fallout.
- Target hooks and backend helpers:
  - `targetm.spill_class`
  - `targetm.hard_regno_mode_ok`
  - `assign_stack_local`
  - `spill_slot_alignment`
  - `set_mem_attrs_for_spill`
- LRA/IRA shared state: `lra_reg_info`, `reg_renumber`, `hard_regs_spilled_into`, `ira_former_scratch_p`, `df_get_live_in/out`, insn-recognition caches, and dump facilities.

## Integration Points
- Consumes live ranges, conflict sets, and `biggest_mode` information from `lra-lives.cc`.
- Feeds changed insns back into the LRA constraint pipeline via `lra_push_insn_and_update_insn_regno_info` and alternative resets.
- Maintains shared-slot live ranges so later emergency spills can reuse or avoid existing slots safely.
- Finalization here is the handoff point from LRA-specific pseudo world to ordinary hard-register RTL expected by later compiler passes.

## Risks
- Slot sharing correctness depends on live-range accuracy. If ranges are stale, shared spill slots can overlap in time and corrupt values.
- Spill-to-hard-register mode is target-sensitive and uses per-program-point reservation over `lra_live_max_point`; missing conflicts or setjmp/call interactions would be unsafe.
- `remove_pseudos` rewrites deep RTL and debug/CFA note structures recursively. Missing a pseudo reference can leave invalid RTL; overaggressive rewrites can damage debug info.
- Late frame-pointer elimination failure is especially delicate because it can trigger additional spills after initial slot assignment.

## Test/Build Signals
- Dump output includes:
  - hard-register spill decisions
  - slot composition and width
  - messages for insns changed to memory
  - debug-insn resets after pseudo removal
- Assertions verify nonempty live ranges for spilled pseudos and nonintersecting slot merges.
- Observable final cleanup effects include deletion of temporary clobbers, LRA markers, redundant moves, and stale debug insns.
- Although this file does not push its own timevar, its side effects are visible in subsequent constraint-pass dumps and in final RTL after LRA completion.
