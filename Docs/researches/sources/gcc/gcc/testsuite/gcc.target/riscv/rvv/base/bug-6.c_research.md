# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/bug-6.c

## Purpose
This compile-only code-generation test is a targeted regression for a previously broken RVV path. It keeps the reduced trigger case in the testsuite so backend, intrinsic expander, or scheduler changes do not reintroduce the same miscompile, ICE, or wrong-code pattern.

## Important APIs/data structures
Compiler builtins under test: `__builtin_memcpy`. Key vector/data types: `A`, `B`. Defined functions: `f3`. File-scope objects that carry test state or fixtures: `y`, `u`.

## Control flow
The file defines 1 top-level function(s): `f3`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Build options pin the target configuration to `-march=rv64gcv -mabi=lp64d -O3 -ftree-vectorize`. The DejaGnu action is `compile`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code.

## Risks
As a regression test, the risk is that later cleanups erase the minimal reproducer's sensitivity and allow the original bug class to return unnoticed.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv64gcv -mabi=lp64d -O3 -ftree-vectorize`.
