# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/bug-4.c

## Purpose
This runtime regression test is a targeted regression for a previously broken RVV path. It keeps the reduced trigger case in the testsuite so backend, intrinsic expander, or scheduler changes do not reintroduce the same miscompile, ICE, or wrong-code pattern.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vle32_v_f32m1`, `__riscv_vfnmsub_vf_f32m1`, `__riscv_vse32_v_f32m1`. Compiler builtins under test: `__builtin_abort`. Key vector/data types: `vfloat32m1_t`. Defined functions: `main`.

## Control flow
The file defines 1 top-level function(s): `main`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated. The file also contains 1 conditional check(s), typically for runtime validation or abort-on-mismatch behavior. A `main` function drives end-to-end execution, initializes sample values, and aborts on observable mismatches.

## Dependencies
Headers: `"riscv_vector.h"`, `<stdio.h>`. Build options pin the target configuration to `-O2`. The DejaGnu action is `run target riscv_v`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. Runtime cases additionally depend on simulator or hardware execution for the selected RVV target, so they validate observable behavior rather than only assembler text.

## Risks
As a regression test, the risk is that later cleanups erase the minimal reproducer's sensitivity and allow the original bug class to return unnoticed.

## Test/build signals
Mode: `run target riscv_v`. Command-line options: `-O2`.
