# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/float-point-frm-error.c

## Purpose
This diagnostic compile test validates argument range checking for FRM-immediate RVV intrinsics. It makes sure out-of-range rounding-mode constants are rejected at compile time with a precise error.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vfadd_vv_f32m1_rm`, `__riscv_vse32_v_f32m1`. Key vector/data types: `vfloat32m1_t`, `float32_t`. Defined functions: `test_float_point_frm_error`.

## Control flow
The file defines 1 top-level function(s): `test_float_point_frm_error`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64 -O3`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. They are tightly coupled to CSR-management logic for FRM or VXRM, so register allocation, scheduler motion, and instruction-combining passes all influence the final result.

## Risks
CSR-management bugs are a key risk here: missing saves, redundant restores, or leaked rounding mode changes can produce either wrong answers or unnecessary serialization.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64 -O3`. Expected diagnostics: `passing 5 to argument 3 of '__riscv_vfadd_vv_f32m1_rm', which expects a value in the range \[0, 4\]`, `passing 6 to argument 3 of '__riscv_vfadd_vv_f32m1_rm', which expects a value in the range \[0, 4\]`, `passing 8 to argument 3 of '__riscv_vfadd_vv_f32m1_rm', which expects a value in the range \[0, 4\]`.
