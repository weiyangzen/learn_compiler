# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/integer_compare_insn_shortcut.c

## Purpose
This compile test exercises compare idioms where both RVV operands are the same value. It exists to keep shortcut or canonical instruction selection stable for self-compare patterns across mask widths.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vmseq_vv_i8m8_b1`, `__riscv_vmseq_vv_i8m4_b2`, `__riscv_vmseq_vv_i8m2_b4`, `__riscv_vmseq_vv_i8m1_b8`, `__riscv_vmseq_vv_i8mf2_b16`, `__riscv_vmseq_vv_i8mf4_b32`, `__riscv_vmseq_vv_i8mf8_b64`, `__riscv_vmsne_vv_i8m8_b1`, `__riscv_vmsne_vv_i8m4_b2`, `__riscv_vmsne_vv_i8m2_b4`, and 60 more. Key vector/data types: `vbool1_t`, `vint8m8_t`, `vbool2_t`, `vint8m4_t`, `vbool4_t`, `vint8m2_t`, `vbool8_t`, `vint8m1_t`, `vbool16_t`, `vint8mf2_t`, `vbool32_t`, `vint8mf4_t`, and 9 more. Defined functions: `test_shortcut_for_riscv_vmseq_case_0`, `test_shortcut_for_riscv_vmseq_case_1`, `test_shortcut_for_riscv_vmseq_case_2`, `test_shortcut_for_riscv_vmseq_case_3`, `test_shortcut_for_riscv_vmseq_case_4`, `test_shortcut_for_riscv_vmseq_case_5`, `test_shortcut_for_riscv_vmseq_case_6`, `test_shortcut_for_riscv_vmsne_case_0`, `test_shortcut_for_riscv_vmsne_case_1`, `test_shortcut_for_riscv_vmsne_case_2`, and 60 more.

## Control flow
The file defines 70 top-level function(s): `test_shortcut_for_riscv_vmseq_case_0`, `test_shortcut_for_riscv_vmseq_case_1`, `test_shortcut_for_riscv_vmseq_case_2`, `test_shortcut_for_riscv_vmseq_case_3`, `test_shortcut_for_riscv_vmseq_case_4`, `test_shortcut_for_riscv_vmseq_case_5`, `test_shortcut_for_riscv_vmseq_case_6`, `test_shortcut_for_riscv_vmsne_case_0`, `test_shortcut_for_riscv_vmsne_case_1`, `test_shortcut_for_riscv_vmsne_case_2`, and 60 more. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
Canonicalization regressions are a risk: shortcut identities and literal-zero handling can start emitting larger or less stable instruction sequences if simplification rules change.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Final checks: `scan-assembler-times vmclr\.m\sv[0-9] 35`, `scan-assembler-times vmset\.m\sv[0-9] 35`. Assembler/tree expectations mention `vmclr\.m\sv[0-9]`, `vmset\.m\sv[0-9]`.
