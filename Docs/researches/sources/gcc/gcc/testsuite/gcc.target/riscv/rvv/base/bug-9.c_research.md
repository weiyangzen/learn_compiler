# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/bug-9.c

## Purpose
This diagnostic compile test is a targeted regression for a previously broken RVV path. It keeps the reduced trigger case in the testsuite so backend, intrinsic expander, or scheduler changes do not reintroduce the same miscompile, ICE, or wrong-code pattern.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vfadd_vv_f16m1_rm`. Key vector/data types: `vfloat16m1_t`. Defined functions: `f0`.

## Control flow
The file defines 1 top-level function(s): `f0`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"riscv_vector.h"`. Build options pin the target configuration to `-march=rv64gcv -mabi=lp64d -O2`, `-march=rv32gcv -mabi=ilp32d -O2`. The DejaGnu action is `assemble`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins.

## Risks
As a regression test, the risk is that later cleanups erase the minimal reproducer's sensitivity and allow the original bug class to return unnoticed.

## Test/build signals
Mode: `assemble`. Command-line options: `-march=rv64gcv -mabi=lp64d -O2`, `-march=rv32gcv -mabi=ilp32d -O2`.
