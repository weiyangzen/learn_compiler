# Research: sources/gcc/gcc/config/csky/csky-protos.h

## Purpose
This header is the public prototype surface for the C-SKY backend implementation. It declares the functions that other C-SKY target source files, machine descriptions, and GCC glue code rely on for address recognition, instruction emission/printing, prologue and epilogue expansion, PIC/TLS handling, argument processing, and target-specific cost or helper logic.

## Important APIs/data structures
- Address and operand predicates:
  `csky_simple_addr_operand_p`, `csky_symbolic_address_p`, `csky_legitimate_pic_operand_p`, `csky_valid_mem_constraint_operand`.
- Preprocessor/builtin setup:
  `csky_cpu_cpp_builtins`.
- Constant/immediate helpers:
  `csky_inlinable_constant`, `csky_shifted_imm8_constant`.
- Output and split helpers:
  `csky_output_move`, `csky_output_movedouble`, `csky_output_ck801_move`, `csky_output_ck801_movedouble`, `csky_output_call`, `csky_output_casesi`, `csky_split_and`, `csky_split_ior`, `csky_split_xor`.
- Compare/expand hooks:
  `csky_emit_compare`, `csky_emit_compare_float`, `csky_init_expanders`, `csky_expand_prologue`, `csky_expand_epilogue`, `csky_output_return_instruction`, `csky_set_eh_return_address`.
- Address materialization and symbol discovery:
  `csky_symbol_mentioned_p`, `csky_label_mentioned_p`, `csky_legitimize_pic_address`, `csky_tls_referenced_p`, `csky_legitimize_tls_address`.
- ABI/frame/calling helpers:
  `csky_return_addr`, `csky_initial_elimination_offset`, `csky_compute_pushpop_length`, `csky_init_cumulative_args`, `csky_get_movedouble_length`.
- Default cost/policy helpers:
  `csky_default_branch_cost`, `csky_default_logical_op_non_short_circuit`.
- FPUv3-specific helpers:
  `fpuv3_output_move`, `fpuv3_const_double_rtx`.

## Control flow
- This file has no executable logic; its control role is interface definition.
- It partitions the backend into recognizable subsystems:
  predicates feed recognition and constraints;
  output helpers feed final assembly emission;
  expanders and frame helpers feed RTL generation;
  PIC/TLS helpers feed address legalization;
  ABI helpers feed argument and return handling.
- The `#ifdef RTX_CODE` guard around compare emitters shows that some declarations are only valid when RTL opcode enums are in scope, which is a compile-time interface constraint rather than runtime flow.

## Dependencies
- Depends on GCC core types such as `rtx`, `rtx_insn`, `machine_mode`, `HOST_WIDE_INT`, `cpp_reader`, `tree`, and `CUMULATIVE_ARGS`.
- Assumes matching definitions exist in the C-SKY backend source files and machine-description support code.
- Supports companion environment headers such as `csky-elf.h` and `csky-linux-elf.h` indirectly by exposing the functional backend surface they configure.

## Integration points
- Integrates with machine descriptions and output templates that call C helpers for move emission, call formatting, compare expansion, or casesi output.
- Integrates with GCC target hooks through prologue/epilogue, return-address, elimination-offset, and cumulative-argument helpers.
- Integrates with PIC/TLS lowering by exposing legality checks and address-legitimization entry points.
- Integrates with architecture variants through CK801-specific move emitters and FPUv3-specific helpers.

## Risks
- Because this is only a declaration file, the primary risk is interface drift: signatures here must stay synchronized with backend definitions and call sites.
- The header mixes generic C-SKY interfaces with sub-architecture-specific ones (`ck801`, `fpuv3`), so feature gating needs to stay consistent in the implementation to avoid dead declarations or accidental misuse.
- Missing includes or compile-order assumptions around types like `RTX_CODE`, `CUMULATIVE_ARGS`, or `cpp_reader` could cause fragile build dependencies.

## Test/build signals
- The most direct signal is backend compilation: mismatched prototypes, missing definitions, or stale call sites should fail at compile or link time.
- Functional target tests for argument passing, PIC/TLS codegen, move expansion, and prologue/epilogue emission are relevant because those are the most prominent declared interfaces.
- Variant-specific tests for CK801 and FPUv3 paths are especially important, since this header exposes specialized helpers that could otherwise go unexercised.
