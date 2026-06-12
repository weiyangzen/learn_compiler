# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/binop_vx_constraint-97.c

## Purpose
This compile-only code-generation test exercises RVV vector-scalar binary intrinsics in `binop_vx_constraint-97` and checks that GCC satisfies operand constraints by selecting legal vector forms or tied-undisturbed forms without introducing redundant move instructions.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vle64_v_i64m1`, `__riscv_vle64_v_i64m1_tu`, `__riscv_vsadd_vx_i64m1`, `__riscv_vse64_v_i64m1`. Key vector/data types: `vint64m1_t`. Defined functions: `f0`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`.

## Control flow
The file defines 7 top-level function(s): `f0`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64d -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
The main risk is silent code-quality or correctness regression when operand constraints are tightened, because GCC may start inserting extra `vmv`/`vmv1r` copies or choose an illegal tied form under pressure.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64d -O3`. Final checks: `check-function-bodies "**" ""`. Assembler/tree expectations mention `**`.
