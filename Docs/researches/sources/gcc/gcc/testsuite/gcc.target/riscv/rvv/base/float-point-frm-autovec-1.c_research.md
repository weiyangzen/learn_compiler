# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/float-point-frm-autovec-1.c

## Purpose
This compile test mixes explicit RVV rounding-mode intrinsics with ordinary scalar FP code so the autovectorizer and scheduler must preserve rounding-mode semantics across both regions.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vfsub_vv_f32m1_rm`. Key vector/data types: `vfloat32m1_t`. Defined functions: `test_1`, `test_2`, `test_3`.

## Control flow
The file defines 3 top-level function(s): `test_1`, `test_2`, `test_3`. Control flow includes 3 loop construct(s), which usually model repeated vector operations or force the backend to keep values live across iterations.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mrvv-vector-bits=zvl -ffast-math -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. They are tightly coupled to CSR-management logic for FRM or VXRM, so register allocation, scheduler motion, and instruction-combining passes all influence the final result.

## Risks
CSR-management bugs are a key risk here: missing saves, redundant restores, or leaked rounding mode changes can produce either wrong answers or unnecessary serialization.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mrvv-vector-bits=zvl -ffast-math -mabi=lp64 -O3`. Final checks: `check-function-bodies "**" ""`. Assembler/tree expectations mention `**`.
