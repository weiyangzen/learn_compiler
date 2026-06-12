# Research: sources/gcc/gcc/rtl-ssa/movement.h

## Purpose
This header implements the core legality analysis for moving RTL SSA instructions within an extended basic block. It defines range-adjustment helpers, insertion-point canonicalization, and templated analyses that constrain a candidate move according to defs, uses, dead ranges, memory accesses, and ABI call clobbers.

## Important APIs and data structures
- `can_move_insn_p(insn_info *)` is declared here and implemented in `movement.cc`.
- Range helpers:
  - `move_later_than`
  - `move_no_earlier_than`
  - `move_no_later_than`
  - `move_earlier_than`
  - `canonicalize_move_range`
- Insertion check:
  - `can_insert_after(insn_info *)` allows insertion after basic-block heads and non-control-flow real instructions.
- Templated movement restrictors:
  - `restrict_movement_for_dead_range`
  - `restrict_movement_for_defs`
  - `restrict_movement_for_uses`
- Key data structures are `insn_range_info`, `insn_info`, `def_array`, `use_array`, `def_lookup`, `ebb_info`, `bb_info`, and the ignore-predicate objects expected to implement `should_ignore_def` and `should_ignore_insn`.

## Control flow
- The helper range functions are pure transformations on inclusive insertion ranges. They convert constraints like "after X" or "before Y" into a narrowed `insn_range_info`.
- `canonicalize_move_range` repairs a range so both endpoints are valid insertion anchors. It walks forward from `first` and backward from `last`, skipping labels, barriers, or other noninsertable positions, and invalidates the range if no legal anchor remains.
- `restrict_movement_for_dead_range` constrains where an instruction can define or clobber a register that must stay dead:
  1. Query the nearest definitions via `crtl->ssa->find_def(full_register(regno), insn)`.
  2. If there is no relevant prior def in the current EBB, inspect liveness on EBB entry and block entry using `DF_LR_IN`.
  3. Otherwise, stop movement after the previous relevant access.
  4. Stop movement before the next relevant use or def.
  5. Canonicalize the resulting range.
- `restrict_movement_for_defs` loops over each definition of the moving instruction:
  1. Ignore temporary defs introduced for insertion bookkeeping.
  2. Search backward and forward for conflicting accesses to the same resource.
  3. If the def targets a hard register and is not merely a clobber, also bound movement around EBB call-clobber groups.
  4. If the instruction defines memory, keep the move inside the original basic block because the header explicitly says the analysis is not strong enough to prove cross-block store motion safe.
- `restrict_movement_for_uses` loops over each use:
  1. Ignore undefined uses and debug-instruction uses.
  2. Require the moved instruction to remain after its reaching def unless that def or its instruction is covered by the ignore predicates.
  3. Bound the end of the live range against later conflicting accesses.
  4. For hard-register uses, stop before later call clobbers in the same EBB.
  5. For memory uses, prevent motion into an earlier basic block.

## Dependencies
- Relies on the RTL SSA internals for access traversal: `first_access`, `last_access`, `prev_access`, `next_access`, `access_insn`, `memory_access`, `prev_call_clobbers`, and `next_call_clobbers`.
- Uses GCC dataflow liveness (`DF_LR_IN`), resource modeling (`resource_info`, `full_register`), and hard-register predicates/macros.
- Assumes the ignore predicate type conforms structurally; there is no base-class virtual dispatch. `ignore_nothing`, `ignore_insn`, and `ignore_changing_insns` from `predicates.h`/`member-fns.inl` are the intended adapters.

## Integration points
- This header is the central decision engine for passes that want to relocate RTL SSA instructions without recomputing full legality from scratch.
- `function_info::add_regno_clobber` in `member-fns.inl` directly calls `restrict_movement_for_dead_range` to validate newly introduced clobbers.
- The logic bridges SSA structure with classic backend services: SSA def-use chains, DF liveness, and ABI call-clobber summaries all contribute to the final move range.

## Risks
- The comments state repeatedly that the analysis is only correct for motion within a single extended basic block. Callers that attempt cross-EBB motion using these helpers would be outside the modeled safety envelope.
- Memory motion is intentionally conservative, especially for stores and loads. That avoids unsoundness but can suppress profitable motion; the file itself notes speculative loads as a possible future relaxation.
- The ignore-predicate contract is powerful and easy to misuse. If callers ignore an instruction or def without actually preserving ordering elsewhere, these helpers can approve invalid motion.
- Range invalidation is represented structurally rather than with a dedicated error type. Callers need to honor `bool(move_range)`/return values consistently.

## Test/build signals
- There are no file-local unit tests in the provided subset.
- Build coverage is strong because these are templates and inline helpers instantiated by movement-capable RTL SSA passes.
- The presence of explicit comments about EBB-only correctness and memory restrictions is itself a signal: validation should focus on motion transforms around block boundaries, calls, and debug uses.
