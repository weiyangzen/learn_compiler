# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/bug-2.c

## Purpose
This compile-only code-generation test is a targeted regression for a previously broken RVV path. It keeps the reduced trigger case in the testsuite so backend, intrinsic expander, or scheduler changes do not reintroduce the same miscompile, ICE, or wrong-code pattern.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vle32_v_f32m4`, `__riscv_vle32_v_u32m4`, `__riscv_vle64_v_u64m8`, `__riscv_vle64_v_f64m8`, `__riscv_vle8_v_i8m1`, `__riscv_vle8_v_u8m1`, `__riscv_vmsltu_vx_u32m4_b8`, `__riscv_vmsltu_vv_u32m4_b8`, `__riscv_vmsgeu_vx_u64m8_b8`, `__riscv_vmfne_vv_f64m8_b8`, and 14 more. Key vector/data types: `vfloat32m4_t`, `vuint32m4_t`, `vuint64m8_t`, `vfloat64m8_t`, `vint8m1_t`, `vuint8m1_t`, `vbool8_t`. Defined functions: `f0`.

## Control flow
The file defines 1 top-level function(s): `f0`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv32gcv -mabi=ilp32d -O2`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
As a regression test, the risk is that later cleanups erase the minimal reproducer's sensitivity and allow the original bug class to return unnoticed.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv32gcv -mabi=ilp32d -O2`.
