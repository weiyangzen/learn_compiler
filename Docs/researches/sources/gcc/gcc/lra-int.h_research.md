# Research: sources/gcc/gcc/lra-int.h

## Purpose
This header is the shared internal contract for GCC's Local Register Allocator. It defines the core data structures exchanged among LRA subpasses and declares the exported functions and global state that let constraints, live-range building, assignment, spilling, rematerialization, and elimination cooperate on the same RTL and pseudo-register metadata.

## Important APIs/Data Structures
- `struct lra_live_range`: ordered linked-list node describing a pseudo's `[start, finish]` liveness interval plus `start_next` support for same-start grouping.
- `struct lra_copy`: weighted pseudo-to-pseudo copy relation used by assignment/coalescing heuristics.
- `class lra_reg`: central per-register record containing:
  - `insn_bitmap`
  - hard-register conflict and exclusion sets
  - preferred hard regs and profits
  - reference counts and frequency
  - value-number/offset tracking
  - `biggest_mode`
  - live ranges and copy lists
- `struct lra_operand_data`, `struct lra_insn_reg`, `struct lra_static_insn_data`: static and per-occurrence operand metadata used by insn recognition, constraint solving, and liveness.
- `class lra_insn_recog_data`: LRA's cached insn representation, including chosen alternative, SP offset, operand/dup locations, hard-reg arg/clobber arrays, and discovered register occurrences.
- Pass-control constants:
  - `LRA_MAX_INSN_RELOADS`
  - `LRA_LOSER_COST_FACTOR`
  - `LRA_MAX_REJECT`
  - `LRA_MAX_ASSIGNMENT_ITERATION_NUMBER`
  - `LRA_MAX_FAILED_SPLITS`
  - `LRA_MAX_INHERITANCE_PASSES`
  - `LRA_MAX_REMATERIALIZATION_PASSES`
- Inline helpers:
  - `lra_get_regno_hard_regno`
  - `lra_change_class`
  - `lra_update_dup`
  - `lra_update_operator_dups`
  - `lra_get_insn_recog_data`
  - `lra_update_reg_val_offset`
  - `lra_reg_val_equal_p`
  - `lra_assign_reg_val`
  - `lra_update_biggest_mode`

## Control Flow
This file does not implement a pass itself, but it defines the dataflow between passes. LRA builds and updates `lra_reg_info` and `lra_insn_recog_data` incrementally as constraints rewrite insns, live-range analysis recomputes conflicts, spill/remat phases add new insns, and finalization mutates pseudos into hard regs or memory. Inline helpers are intentionally lightweight so other files can update shared metadata without extra call overhead in hot loops.

The declarations also encode pass ordering assumptions. For example:
- live-range code exports builders and reset/finish hooks,
- spill and remat passes export one-shot subpass entry points,
- elimination exports insn-local and whole-pass interfaces,
- assignment/coalescing exports iteration counters and core driver functions.

## Dependencies
- GCC RTL/backend types such as `rtx`, `rtx_insn`, `machine_mode`, `HARD_REG_SET`, `bitmap_head`, `alternative_mask`, and `operand_alternative`.
- Global GCC register-allocation state including `reg_renumber`, `reg_class_names`, `setup_reg_classes`, and target register-mode information.
- Implementation files throughout LRA and IRA, referenced by grouped declarations for `lra.cc`, `lra-constraints.cc`, `lra-lives.cc`, `lra-assigns.cc`, `lra-coalesce.cc`, `lra-spills.cc`, `lra-remat.cc`, and `lra-eliminations.cc`.

## Integration Points
- Every listed LRA subpass includes this header and relies on its structural invariants.
- `lra_insn_recog_data` bridges recognizer output with operand rewriting, note maintenance, and alternative selection.
- `lra_reg` bridges liveness, value tracking, copy preferences, spill decisions, and final assignment.
- The header centralizes shared globals such as `lra_dump_file`, `lra_no_alloc_regs`, iteration counters, new-regno boundaries, and pseudo bitmaps, making it the coordination surface for the entire allocator pipeline.

## Risks
- Structural coupling is high: changing any field layout here requires corresponding updates in initialization code, especially comments warning about synchronized initializers in `lra.cc`.
- Many passes assume ordered live ranges, valid `insn_bitmap` membership, and consistent `icode`/operand caches. If any producer breaks those invariants, failures surface far away.
- Inline helpers like `lra_get_insn_recog_data` rely on callers keeping insn metadata invalidated after mutation; stale caches can silently poison later subpasses.
- The iteration-limit macros are part of LRA's cycle-prevention strategy. Changing them without understanding interaction among spill, split, inheritance, and remat passes risks nontermination or quality regressions.

## Test/Build Signals
- Compile-time guards check macro relationships, e.g. `#error` on inconsistent pass-iteration bounds.
- Assertions include `lra_assert` mapped to `gcc_checking_assert`.
- The declared dump interfaces (`lra_dump_insns_if_possible`, bitmap dumps, debug printers) are the main observability hooks for any implementation that includes this header.
- Build breaks are likely if field layouts diverge from companion initializers or if declaration signatures drift from implementing `.cc` files.
