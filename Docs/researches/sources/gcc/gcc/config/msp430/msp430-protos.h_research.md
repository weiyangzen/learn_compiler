# Research: sources/gcc/gcc/config/msp430/msp430-protos.h

## Purpose
Declares the MSP430 backend entry points exported across translation units for prologue/epilogue expansion, argument handling, assembler output, helpers for addressing and mode decisions, and target-specific builtins/attributes.

## Important APIs/data structures
- Prologue/epilogue and EH: `msp430_expand_prologue`, `msp430_expand_epilogue`, `msp430_expand_eh_return`, `msp430_eh_return_stackadj_rtx`, `msp430_incoming_return_addr_rtx`, `msp430_return_addr_rtx`.
- ABI helpers: `msp430_init_cumulative_args`, `msp430_initial_elimination_offset`, `msp430_hard_regno_nregs_*`.
- Instruction/operand helpers: `msp430_split_movsi`, `msp430_split_addsi`, `msp430_fixup_compare_operands`, `msp430_subreg`, `msp430_expand_shift`, `msp430_output_asm_shift_insns`.
- Front-end/asm glue: `msp430_register_pragmas`, `msp430_output_labelref`, `msp430_output_aligned_decl_common`, `msp430_start_function`.
- Target capability queries: `msp430_hwmult_enabled`, `msp430_use_f5_series_hwmult`, `msp430_has_hwmult`, `msp430_op_not_in_high_mem`, `msp430x_insn_required`, `msp430_is_interrupt_func`, `msp430_mcu_name`.

## Control flow
- No executable logic here, but the prototypes expose the main backend seams: generic GCC code calls into these routines at well-defined phases such as RTL expansion, reload, asm output, and front-end registration.

## Dependencies
- Depends on GCC types like `rtx`, `tree`, `machine_mode`, and `CUMULATIVE_ARGS`.
- The `#ifdef RTX_CODE` block limits shift-related declarations to contexts where RTL opcode enums are visible.

## Integration points
- Shared by `msp430.cc`, `msp430-c.cc`, and any target description code that references handwritten backend helpers.
- Provides the declarations that corresponding macros in `msp430.h` and hook assignments in `msp430.cc` rely on.

## Risks
- The header centralizes many cross-file contracts; stale prototypes would cause hard-to-debug ABI mismatches between C++ compilation units.
- Several functions are tightly coupled to mode and address-space conventions, so changes in `Pmode` or `PSImode` semantics must be reflected here and in callers.

## Test/build signals
- Build signal: all MSP430 translation units should compile cleanly against this header without signature drift.
- Functional target tests should cover at least one path for each major family of hooks: ABI lowering, asm printing, EH, and large-memory address handling.
