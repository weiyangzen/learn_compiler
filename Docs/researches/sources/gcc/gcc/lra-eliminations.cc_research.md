# Research: sources/gcc/gcc/lra-eliminations.cc

## Purpose
This file implements LRA's register-elimination logic for RTL hard registers such as frame pointer, argument pointer, and stack pointer aliases. Its core job is to keep eliminable registers usable throughout LRA by tracking changing offsets, rewriting RTL operands before constraint passes, and performing the final destructive replacement of eliminable registers with their chosen hard-register bases.

## Important APIs/Data Structures
- `class lra_elim_table`: per-elimination record containing `from`, `to`, `offset`, `previous_offset`, `can_eliminate`, cached `REG` RTX nodes, and transition state.
- `reg_eliminate`: global elimination table initialized from target `ELIMINABLE_REGS`.
- `elimination_map[FIRST_PSEUDO_REGISTER]`: current chosen elimination per hard register source.
- `self_elim_table` and `self_elim_offsets[]`: fallback mechanism used when an elimination becomes impossible and offsets must be restored relative to the original register.
- `lra_eliminate_regs_1(...)`: recursive RTL transformer that rewrites eliminable registers in operands, addresses, notes, and nested expressions.
- `eliminate_regs_in_insn(...)`: insn-level driver that updates operands, handles special `single_set` cases, and re-recognizes the insn when needed.
- `update_reg_eliminate(...)`: recomputes target frame layout, refreshes offsets and feasibility, tracks changed insns, updates register-value offsets, and spills pseudos assigned to now-unusable hard regs.
- Exported entry points:
  - `lra_eliminate(bool final_p, bool first_p)`
  - `lra_eliminate_regs(...)`
  - `lra_get_elimination_hard_regno(...)`
  - `lra_update_sp_offset(...)`
  - `lra_update_fp2sp_elimination(...)`
  - `lra_fp_pseudo_p()`
  - `lra_eliminate_reg_if_possible(...)`

## Control Flow
`lra_eliminate` is the pass entry. On the first invocation it calls `init_elimination`, which builds the elimination table, records per-insn stack-pointer offsets, and scans RTL with `mark_not_eliminable` to disable unsafe eliminations. On non-final passes, `update_reg_eliminate` recomputes frame layout and offsets, detects elimination-state changes, spills pseudos occupying forbidden hard regs, and gathers insns whose offsets changed. Those insns are then processed by `process_insn_for_elimination`, which calls `eliminate_regs_in_insn` and queues the result for another constraint pass.

`lra_eliminate_regs_1` is the recursive engine. It handles bare `REG`, `PLUS`, `MULT`, `SUBREG`, `MEM`, notes, and generic RTX vectors while preserving address canonical form with helpers like `form_sum` and `move_plus_up`. It supports three modes: destructive substitution, incremental offset update, and full elimination. The function also tracks whether nonzero elimination-to-SP offsets have been materialized through `elimination_2sp_occurred_p`.

Final elimination reuses the same machinery but processes every insn that still references an eliminable register and requires no offset changes afterward. If frame-pointer-to-stack-pointer elimination later becomes illegal, `lra_update_fp2sp_elimination` disables that path, optionally completes live ranges, recomputes slot live ranges, and spills pseudos assigned to the hard frame pointer.

## Dependencies
- Target hooks and macros: `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`, `targetm.can_eliminate`, `targetm.compute_frame_layout`, `targetm.frame_pointer_required`.
- RTL manipulation and validation helpers: `validate_change`, `recog`, `recog_memoized`, `simplify_gen_subreg`, `replace_equiv_address_nv`, `plus_constant`, `gen_rtx_*`.
- LRA shared state from `lra-int.h`: insn-recognition data, reg info, insn stacks, live-range completion, slot-range recomputation, spill helpers, and dump support.
- IRA and backend globals such as `reg_renumber`, `ira_reg_equiv`, `frame_pointer_needed`, `stack_pointer_rtx`, `hard_frame_pointer_rtx`, `eliminable_regset`, `lra_no_alloc_regs`.

## Integration Points
- Runs before and between LRA constraint passes to keep offsets in sync with stack growth and address validity.
- Feeds changed insns back to the main LRA worklist via `lra_push_insn` and `lra_process_new_insns`.
- Coordinates with live-range and spill code when an elimination becomes invalid and pseudos assigned to affected hard regs must be spilled.
- Updates `lra_reg_info[].offset` through `lra_update_reg_val_offset`, affecting later value-tracking and copy/coalescing logic.
- Provides the final hard-register elimination used by later GCC RTL passes outside LRA through `lra_eliminate_regs`.

## Risks
- Offset correctness is fragile around stack-pointer-relative elimination; the file explicitly tracks cases where nonzero SP elimination has already occurred and asserts against unsafe late reversals.
- `mark_not_eliminable` must conservatively detect all RTL patterns that mutate or expose elimination source/target registers; missing a case can produce invalid substitutions.
- The code mutates and re-recognizes insns in place. If operand/dup state or `INSN_CODE` is stale, later passes can see inconsistent LRA metadata.
- Late failure of frame-pointer elimination can cascade into additional spills and slot reuse updates. Incomplete live-range information here would risk incorrect slot sharing or bad reload behavior.

## Test/Build Signals
- Timevar instrumentation: `TV_LRA_ELIMINATE`.
- Dump hooks:
  - `lra_debug_elim_table`
  - `"New elimination table:"`
  - messages about unusable eliminations, chosen replacements, spilled pseudos, and inserted elimination insns in `lra_dump_file`.
- Internal checking relies on many `lra_assert` / `gcc_assert` conditions, especially around offset transitions and impossible SP-elimination reversals.
- Re-recognition and constraint-stack pushes are observable side effects that should appear in LRA dumps after stack-layout-changing transformations.
