# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/bug-8.c

## Purpose
This compile-only code-generation test is a targeted regression for a previously broken RVV path. It keeps the reduced trigger case in the testsuite so backend, intrinsic expander, or scheduler changes do not reintroduce the same miscompile, ICE, or wrong-code pattern.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vmacc_vx_i64m1`, `__riscv_vnmsac_vx_i64m1`, `__riscv_vmadd_vx_i64m8`, `__riscv_vnmsub_vx_i64m1`. Key vector/data types: `vint64m1_t`, `vint64m8_t`. Defined functions: `f1`, `f2`, `f3`, `f4`.

## Control flow
The file defines 4 top-level function(s): `f1`, `f2`, `f3`, `f4`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64d -O0`, `-march=rv32gcv -mabi=ilp32d -O0`. The DejaGnu action is `assemble`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
As a regression test, the risk is that later cleanups erase the minimal reproducer's sensitivity and allow the original bug class to return unnoticed.

## Test/build signals
Mode: `assemble`. Command-line options: `-march=rv64gcv -mabi=lp64d -O0`, `-march=rv32gcv -mabi=ilp32d -O0`.
