# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-5.c

## Purpose
RVV move regression for single-precision floating-point vector objects. It validates that copying `vfloat32*` objects uses `vle32`/`vse32` for fractional LMUL and `vl?re32`/`vs?r` for the larger LMUL cases.

## Important APIs and Data Structures
The file includes `riscv_vector.h` and uses `vfloat32mf2_t`, `vfloat32m1_t`, `vfloat32m2_t`, `vfloat32m4_t`, and `vfloat32m8_t`. DejaGNU directives and regex comments provide the observable contract instead of explicit intrinsics.

## Control Flow
Functions `mov3` through `mov7` each perform one load, one local assignment, and one store. The expected control flow is intentionally trivial so the backend's move lowering can be checked in isolation from other optimizations.

## Dependencies
Dependencies are the RVV target flags `-march=rv32gcv -mabi=ilp32d -O3`, floating-point vector type definitions from `riscv_vector.h`, and DejaGNU body checking.

## Integration Points
This file integrates with the RISC-V GCC testsuite to confirm that floating-point RVV objects follow the same move selection rules as integer RVV objects.

## Risks
Floating-point move selection can regress if backend handling for FP vector modes diverges from integer modes. The assembly regexes also assume a stable naming and grouping strategy for whole-register transfers.

## Test/Build Signals
The only acceptance signal is compile-time pattern matching through `check-function-bodies`; there is no runtime test.
