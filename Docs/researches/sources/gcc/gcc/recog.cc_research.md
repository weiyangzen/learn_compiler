# Research: sources/gcc/gcc/recog.cc

## Purpose
`recog.cc` is GCC's main RTL recognition support implementation. It supplies the runtime around generated instruction recognizers: asm operand validation, grouped RTL change validation, recursive substitution/simplification, address and operand predicates, constraint preprocessing/matching, instruction splitting, peephole2 execution, and several pass entry points that depend on recognition.

## Important APIs/Data Structures
- Global recognizer state: `volatile_ok`, `recog_data`, `recog_op_alt`, `which_alternative`, `raw_constraint_p`, reload/post-split flags.
- Change tracking:
  - `struct change_t`
  - `validate_change_1`, `verify_changes`, `confirm_change_group`, `apply_change_group`, `cancel_changes`
  - `undo_recog_changes` implementation
- Replacement/simplification pipeline:
  - `validate_replace_rtx*`, `validate_replace_src_group`
  - `simplify_while_replacing`
  - `insn_propagation::apply_to_*`
- Operand and asm helpers:
  - `check_asm_operands`, `asm_operand_ok`, `extract_asm_operands`, `asm_noperands`, `decode_asm_operands`, `get_referenced_operands`
- Address/predicate helpers:
  - `memory_address_addr_space_p`, `offsettable_*`, `mode_dependent_address_p`, `memory_operand`, `indirect_operand`
- Constraint engine:
  - `preprocess_constraints`, `preprocess_insn_constraints`, `constrain_operands`, `reg_fits_class_p`
- CFG/pattern transforms:
  - `split_insn`, `split_all_insns`, `split_all_insns_noflow`, `copy_frame_info_to_split_insn`
  - peephole2 state buffers and `peephole2_optimize`
- Pass entry points: `pass_peephole2`, `pass_split_all_insns`, `pass_split_after_reload`, `pass_split_before_sched2`, `pass_split_before_regstack`, `pass_split_for_shorten_branches`, and `recog_init`.

## Control Flow
The file contains several distinct execution paths:

1. Recognition and constraint matching: callers recognize an insn, `extract_insn` fills `recog_data`, `preprocess_constraints` converts raw strings into structured alternatives, and `constrain_operands` walks each enabled alternative, checking matches, earlyclobbers, address legality, and reload-specific relaxations before selecting `which_alternative`.
2. Speculative rewriting: `validate_change_1` records tentative edits, invalidates cached recognition, and defers final checks. `verify_changes` then revalidates addresses or re-recognizes instructions, potentially adding clobbers, and `confirm_change_group` or `cancel_changes` finalizes the batch.
3. Recursive propagation: `validate_replace_rtx_*` and `insn_propagation` descend through RTL, substitute subexpressions, opportunistically simplify them, and route all edits through the same change-group machinery.
4. Instruction splitting and peepholes: `split_insn` calls target splitters, preserves selected notes, and updates post-reload cleanup. `peephole2_optimize` runs a BB-local sliding window driven by liveness and generated `peephole2_insns` patterns.
5. Pass execution: the pass classes wrap the helper routines into standard RTL passes, with gating tied to optimization flags and backend capabilities.

## Dependencies
- Broad GCC backend infrastructure: RTL, CFG, dataflow, reload, target hooks, instruction attributes, and generated machine-description recognizers.
- Target macros/hooks such as `GO_IF_LEGITIMATE_ADDRESS`, `targetm.addr_space.legitimate_address_p`, and optional peephole/splitting support macros.
- Generated data from `insn-config.h`, `insn-attr.h`, and `insn-output`/`insn-recog` products.

## Integration Points
- Central service layer for virtually every RTL optimization that needs to ask "is this still a valid machine instruction?"
- Inline asm checking feeds through the same constraint code used by real machine instructions.
- Split and peephole passes reuse recognition to materialize target-specific optimizations at multiple points in the RTL pipeline.
- Reload/LRA and final emission depend on the phase-aware distinction between loose pre-reload matching and strict post-reload constraints.
- `recog_init` resets target-specific caches when subtarget state changes.

## Risks
- This file is heavily phase-dependent; `reload_completed`, `reload_in_progress`, and `post_ra_split_completed` change legality rules and simplification behavior.
- Global mutable state makes sequencing critical and complicates reentrancy.
- The grouped-change mechanism is powerful but subtle: incorrect object tracking, stale `INSN_CODE`, or missed rollback can corrupt later recognition.
- Address legality is partly target-hook-defined, so portability and correctness depend on backend implementations matching the expectations here.
- Inline asm handling must reconcile user constraints, machine constraints, and RTL normalization; it is a common source of corner cases.

## Test/Build Signals
- Extensive use of `gcc_assert` and checking-only assertions indicates internal consistency is expected to be verified during bootstrap and checking builds.
- Multiple pass definitions advertise pipeline placement through `pass_data` records and `TODO_df_finish`.
- Feature availability is compile-time gated by macros such as `HAVE_peephole2`, `INSN_SCHEDULING`, `HAVE_ATTR_length`, and target stack-register support.
- No standalone tests live in the file; coverage comes from backend regression suites, RTL optimization tests, reload/asm tests, and full compiler bootstrap.
