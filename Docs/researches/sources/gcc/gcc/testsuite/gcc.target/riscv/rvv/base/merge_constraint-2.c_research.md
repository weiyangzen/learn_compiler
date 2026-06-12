# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/merge_constraint-2.c

## Purpose
This compile test stresses RVV merge, compare-mask, and tied-undisturbed constraint handling under loops and deliberate register pressure. The goal is to avoid redundant `vmv`/`vmv1r` copies or CSR spills while still honoring operand constraints.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vle32_v_f32m1`, `__riscv_vfadd_vv_f32m1`, `__riscv_vle32_v_f32m1_tu`, `__riscv_vse32_v_f32m1`, `__riscv_vfadd_vf_f32m1`, `__riscv_vfdiv_vv_f32m1`, `__riscv_vfdiv_vf_f32m1`, `__riscv_vfrdiv_vf_f32m1`, `__riscv_vfsgnj_vv_f32m1`, `__riscv_vfsgnj_vf_f32m1`, and 8 more. Key vector/data types: `vfloat32m1_t`, `vint8mf4_t`, `vbool32_t`. Defined functions: `f0`, `f1`, `f2`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, and 1 more.

## Control flow
The file defines 11 top-level function(s): `f0`, `f1`, `f2`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, and 1 more. Control flow includes 11 loop construct(s), which usually model repeated vector operations or force the backend to keep values live across iterations.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv32gcv -mabi=ilp32d -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
The main risk is silent code-quality or correctness regression when operand constraints are tightened, because GCC may start inserting extra `vmv`/`vmv1r` copies or choose an illegal tied form under pressure.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv32gcv -mabi=ilp32d -O3`. Final checks: `scan-assembler-not vmv1r`. Assembler/tree expectations mention `vmv1r`.
