# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/merge_constraint-3.c

## Purpose
This compile test stresses RVV merge, compare-mask, and tied-undisturbed constraint handling under loops and deliberate register pressure. The goal is to avoid redundant `vmv`/`vmv1r` copies or CSR spills while still honoring operand constraints.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vle16_v_u16m1`, `__riscv_vlm_v_b16`, `__riscv_vmseq_vv_u16m1_b16_mu`, `__riscv_vsm_v_b16`, `__riscv_vmseq_vx_u16m1_b16_mu`, `__riscv_vmsltu_vv_u16m1_b16_mu`, `__riscv_vmsltu_vx_u16m1_b16_mu`. Key vector/data types: `vuint16m1_t`, `vbool16_t`. Defined functions: `f1`, `f2`, `f3`, `f4`.

## Control flow
The file defines 4 top-level function(s): `f1`, `f2`, `f3`, `f4`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated. Inline assembly is used as a barrier or CSR access hook, which prevents undesired optimization and makes architectural state observable.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv32gcv -mabi=ilp32d -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
The main risk is silent code-quality or correctness regression when operand constraints are tightened, because GCC may start inserting extra `vmv`/`vmv1r` copies or choose an illegal tied form under pressure.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv32gcv -mabi=ilp32d -O3`. Final checks: `scan-assembler-not vmv`, `scan-assembler-not csrr`. Assembler/tree expectations mention `vmv`, `csrr`.
