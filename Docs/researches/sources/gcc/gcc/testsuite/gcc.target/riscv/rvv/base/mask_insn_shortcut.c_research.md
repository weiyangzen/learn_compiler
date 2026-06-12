# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mask_insn_shortcut.c

## Purpose
This compile test exercises mask logical intrinsics where both inputs are identical. It checks whether GCC recognizes shortcut opportunities and still emits the canonical RVV mask instruction forms.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vmand_mm_b1`, `__riscv_vmand_mm_b2`, `__riscv_vmand_mm_b4`, `__riscv_vmand_mm_b8`, `__riscv_vmand_mm_b16`, `__riscv_vmand_mm_b32`, `__riscv_vmand_mm_b64`, `__riscv_vmnand_mm_b1`, `__riscv_vmnand_mm_b2`, `__riscv_vmnand_mm_b4`, and 46 more. Key vector/data types: `vbool1_t`, `vbool2_t`, `vbool4_t`, `vbool8_t`, `vbool16_t`, `vbool32_t`, `vbool64_t`. Defined functions: `test_shortcut_for_riscv_vmand_case_0`, `test_shortcut_for_riscv_vmand_case_1`, `test_shortcut_for_riscv_vmand_case_2`, `test_shortcut_for_riscv_vmand_case_3`, `test_shortcut_for_riscv_vmand_case_4`, `test_shortcut_for_riscv_vmand_case_5`, `test_shortcut_for_riscv_vmand_case_6`, `test_shortcut_for_riscv_vmnand_case_0`, `test_shortcut_for_riscv_vmnand_case_1`, `test_shortcut_for_riscv_vmnand_case_2`, and 46 more.

## Control flow
The file defines 56 top-level function(s): `test_shortcut_for_riscv_vmand_case_0`, `test_shortcut_for_riscv_vmand_case_1`, `test_shortcut_for_riscv_vmand_case_2`, `test_shortcut_for_riscv_vmand_case_3`, `test_shortcut_for_riscv_vmand_case_4`, `test_shortcut_for_riscv_vmand_case_5`, `test_shortcut_for_riscv_vmand_case_6`, `test_shortcut_for_riscv_vmnand_case_0`, `test_shortcut_for_riscv_vmnand_case_1`, `test_shortcut_for_riscv_vmnand_case_2`, and 46 more. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
Canonicalization regressions are a risk: shortcut identities and literal-zero handling can start emitting larger or less stable instruction sequences if simplification rules change.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Final checks: `scan-assembler-not vmand\.mm\s+v[0-9]+,\s*v[0-9]+`, `scan-assembler-not vmnand\.mm\s+v[0-9]+,\s*v[0-9]+`, `scan-assembler-not vmnandn\.mm\s+v[0-9]+,\s*v[0-9]+`, `scan-assembler-not vmxor\.mm\s+v[0-9]+,\s*v[0-9]+`, `scan-assembler-not vmor\.mm\s+v[0-9]+,\s*v[0-9]+`, `scan-assembler-not vmnor\.mm\s+v[0-9]+,\s*v[0-9]+`, and 5 more. Assembler/tree expectations mention `vmand\.mm\s+v[0-9]+,\s*v[0-9]+`, `vmnand\.mm\s+v[0-9]+,\s*v[0-9]+`, `vmnandn\.mm\s+v[0-9]+,\s*v[0-9]+`, `vmxor\.mm\s+v[0-9]+,\s*v[0-9]+`, `vmor\.mm\s+v[0-9]+,\s*v[0-9]+`, `vmnor\.mm\s+v[0-9]+,\s*v[0-9]+`, `vmxnor\.mm\s+v[0-9]+,\s*v[0-9]+`, `vmclr\.m\s+v[0-9]+`, and 3 more.
