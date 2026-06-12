# Research: sources/gcc/gcc/config/nds32/nds32-predicates.cc

## Purpose
This file provides operand and pattern validation helpers for the NDS32 backend. The functions are used by predicates and expansion logic to recognize legal multiple load/store sequences, stack push/pop RTL bundles, bit-manipulation immediates, constant encodings, symbol-based memory forms, and constant-vector immediates.

## Important APIs/data structures
- `nds32_consecutive_registers_load_store_p` is the core internal validator for PARALLEL bundles whose elements must be consecutive `SImode` register/memory transfers.
- `nds32_valid_multiple_load_store_p` validates load/store multiple patterns, optionally with a base-increment element (`bim_p`).
- `nds32_valid_stack_push_pop_p` validates prologue/epilogue PARALLEL forms containing general registers, optional `$fp/$gp/$lp`, and a final stack-pointer adjustment.
- Bit-immediate capability checks: `nds32_can_use_bclr_p`, `nds32_can_use_bset_p`, `nds32_can_use_btgl_p`, `nds32_can_use_bitci_p`.
- Constant and addressing predicates: `nds32_symbol_load_store_p`, `nds32_float_mem_operand_p`, `nds32_cond_move_p`, `nds32_const_double_range_ok_p`, `nds32_const_unspec_p`.
- Vector immediate support: `const_vector_to_hwint`, `nds32_valid_CVp5_p`, `nds32_valid_CVs5_p`, `nds32_valid_CVs2_p`, `nds32_valid_CVhi_p`.

## Control flow
- The file begins with structural validation helpers for PARALLEL RTL.
  - `nds32_consecutive_registers_load_store_p` iterates the requested element slice, requires `SET` elements, checks `REG`/`MEM` forms in `SImode`, and enforces monotonically increasing register numbers.
  - `nds32_valid_multiple_load_store_p` derives the active element count, validates the first element, delegates consecutive-register checking, and if `bim_p` is set verifies that element 0 is a base-register update by `count * UNITS_PER_WORD`.
  - `nds32_valid_stack_push_pop_p` scans all elements, infers whether `$fp/$gp/$lp` are present via `reg_mentioned_p`, validates the leading consecutive register block, validates any optional special-register saves/restores in order, then confirms the last element is `(set sp (plus sp const_int))`.
- Immediate-capability helpers compute bit population counts or immediate-constraint satisfaction against target feature flags like `TARGET_EXT_PERF` and `TARGET_ISA_V3`.
- Addressing predicates inspect memory operands after peeling `ZERO_EXTEND`/`SIGN_EXTEND` wrappers and reject forms unsupported by specific instructions, especially symbol/const/LO_SUM operands for floating-point loads and stores.
- Vector-constant helpers pack `V2HI` or `V4QI` elements into a `HOST_WIDE_INT`, respecting endianness, then test whether the resulting encoded immediate fits the backend’s compact vector constraints.

## Dependencies
- GCC RTL/tree infrastructure: `rtl.h`, `tree.h`, `emit-rtl.h`, `recog.h`, `tm-constrs.h`, `insn-attr.h`.
- Generated constraints such as `satisfies_constraint_Iu15` and `satisfies_constraint_Is14`.
- Target macros and register constants including `UNITS_PER_WORD`, `SP_REGNUM`, `FP_REGNUM`, `GP_REGNUM`, `LP_REGNUM`, `TARGET_EXT_PERF`, `TARGET_ISA_V3`, and alignment helpers like `NDS32_SINGLE_WORD_ALIGN_P`.
- The comments reference companion machine-description files such as `predicates.md` and `nds32-multiple.md`, which are the main integration consumers.

## Integration points
- Predicate definitions in the NDS32 `.md` files call these helpers to accept or reject RTL during recognition and combine.
- Prologue/epilogue expanders rely on `nds32_valid_stack_push_pop_p` to ensure bundled save/restore patterns match the backend’s canonical stack forms.
- Instruction selection for bit operations, floating-point memory access, and vector immediates depends on these boolean helpers to choose specialized encodings.
- `nds32-protos.h` exports many of these functions for use across the target backend.

## Risks
- Pattern matching is highly structural and mode-sensitive; alternate but semantically equivalent RTL forms may be rejected if they do not match the exact `SET`/`MEM`/`PLUS` layout expected here.
- Stack push/pop validation assumes ordering of general registers followed by optional `$fp/$gp/$lp` and finally the stack adjustment. If prologue generation changes ordering, predicates will reject valid sequences.
- `nds32_const_double_range_ok_p` converts floating constants through `REAL_VALUE_TO_TARGET_SINGLE`; misuse on non-single encodings or unexpected modes could make range decisions surprising.
- `nds32_const_unspec_p` treats many relocation UNSPECs as not-const-like. Any new relocation code must be added here or later passes may wrongly fold or classify it.

## Test/build signals
- Successful backend build requires these helpers to type-check against generated RTL and constraint APIs.
- Good validation signals include NDS32 tests for multiple load/store recognition, prologue/epilogue generation, bit-manipulation instruction selection, float memory operand legality, and vector-immediate assembly output.
- Regressions are likely to appear as failed recognition, missed instruction combines, backend ICEs from unexpected RTL forms, or changed codegen in NDS32 target tests.
