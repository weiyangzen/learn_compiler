# Research: sources/gcc/gcc/recog.h

## Purpose
`recog.h` declares GCC's RTL instruction recognition interface. It exposes the APIs and shared state used to recognize machine descriptions, preprocess and satisfy operand constraints, validate speculative RTL rewrites, inspect extracted operands, and run peephole/splitting support around the recognizer.

## Important APIs/Data Structures
- Constraint metadata:
  - `MAX_RECOG_ALTERNATIVES`, `alternative_mask`, `ALTERNATIVE_BIT`, `ALL_ALTERNATIVES`
  - `struct operand_alternative`: per-operand/per-alternative summary of register class, matching constraints, earlyclobber, address/memory acceptance, and reject cost.
- Rewrite helpers:
  - `class insn_propagation`: recursive substitution/simplification framework for applying changes inside an instruction while tracking failure reasons and simplification callbacks.
  - `class undo_recog_changes`: RAII rollback for temporarily disabling part of a pending change group.
  - `class insn_change_watermark`: RAII rollback boundary for speculative grouped edits.
- Validation APIs: `validate_change`, `validate_unshare_change`, `verify_changes`, `apply_change_group`, `cancel_changes`, `canonicalize_change_group`, `insn_invalid_p`.
- Recognition/constraint APIs: `recog`, `recog_memoized`, `extract_insn`, `preprocess_constraints`, `constrain_operands`, `extract_constrain_insn_cached`.
- Operand state:
  - `struct recog_data_d`: extracted operand vector, locations, modes, constraints, duplicates, and asm metadata for the current insn.
  - Globals `recog_data`, `which_alternative`, `raw_constraint_p`, and `volatile_ok`.
- Generated-insn metadata:
  - `struct insn_operand_data`, `struct insn_data_d`, `struct insn_gen_fn`
  - `insn_data[]` and target-side cache `target_recog`.

## Control Flow
The common path is: initialize recognizer state, call `recog` or `recog_memoized` to classify an RTL pattern, call `extract_insn` to populate `recog_data`, preprocess constraints, then run `constrain_operands` against enabled alternatives. Transformations use `validate_change` or the higher-level replacement helpers to stage edits, `verify_changes` to ensure the new RTL still recognizes and satisfies constraints, and `confirm_change_group` or `cancel_changes` to commit or roll back. `insn_propagation` builds on that machinery to perform recursive substitution and simplification in a controlled way.

## Dependencies
- GCC tree and RTL infrastructure, plus generated files such as `insn-codes.h` and `insn-output.cc` data.
- Backend types like `reg_class`, `machine_mode`, `basic_block`, and target constraint metadata.
- Dataflow and pass infrastructure indirectly, because many validators rescan instructions and are used by RTL passes.

## Integration Points
- Machine-description-generated recognizer code (`recog`) and output metadata (`insn_data[]`).
- Reload/LRA, final emission, combine/cse-style transformations, peephole2, and post-RA splitting all rely on these APIs.
- Backend target switching uses `target_recog` caches and `recog_init`.
- Inline asm validation uses the same constraint machinery through `check_asm_operands` and related helpers.

## Risks
- The interface is stateful and global: `recog_data`, `which_alternative`, `volatile_ok`, and target caches must be used in the right sequence.
- Constraint handling is phase-sensitive; pre-reload and post-reload behavior intentionally differs.
- `alternative_mask` is fixed-width and must stay in sync with `MAX_RECOG_ALTERNATIVES`.
- Speculative edit APIs are easy to misuse if callers forget commit/rollback boundaries or mix nested change groups incorrectly.

## Test/Build Signals
- Inline helpers contain checking assertions around alternative ranges and change-group invariants.
- The header is tightly coupled to generated files and backend enums; build breakage is likely if machine-description generators and this interface drift apart.
- No standalone tests are embedded here; reliability depends on compiler self-build, RTL regression tests, and backend-specific constraint coverage.
