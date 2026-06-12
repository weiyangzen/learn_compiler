# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-6.c

## Purpose
Compile-only regression for double-precision RVV moves. It verifies that `vfloat64m1_t` through `vfloat64m8_t` copies are emitted as whole-register `vl?re64` and `vs?r` sequences.

## Important APIs and Data Structures
Key data structures are the `vfloat64m1_t`, `vfloat64m2_t`, `vfloat64m4_t`, and `vfloat64m8_t` typedefs from `riscv_vector.h`. The test harness is built from DejaGNU directives and function-body regex comments.

## Control Flow
Each function performs the same minimal flow: load a `vfloat64*` object from the input pointer, assign it to a local vector variable, store it to the output pointer, and return. The expected assembly is limited to the whole-register transfer family.

## Dependencies
It depends on `-march=rv32gcv -mabi=ilp32d -O3`, an RVV-capable toolchain, `riscv_vector.h`, and the testsuite regex matcher.

## Integration Points
The source integrates with GCC's RVV backend coverage to pin down how double-width vector objects are copied after optimization.

## Risks
Backend changes that choose a different but equivalent move strategy, especially around full-register copies, will cause this file to fail. The test deliberately values code-shape stability over flexibility.

## Test/Build Signals
Build success means the file compiles and `check-function-bodies` finds the exact expected whole-register load/store patterns.
