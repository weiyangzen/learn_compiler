# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma-fnmaddXX.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses runtime checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `check_mm_fnmadd_ps`, `check_mm_fnmadd_pd`, `check_mm_fnmadd_sd`, `check_mm_fnmadd_ss`, `fma_test`
- Builtins/intrinsics touched: `_mm_fnmadd_ps`, `_mm_fnmadd_pd`, `_mm_fnmadd_sd`, `_mm_fnmadd_ss`
- Key data structures: arrays `d[4]`, `d[2]`, `a[3]`, `b[3]`
- Included files: `fma-check.h`, `x86intrin.h`, `m256-check.h`

## Control Flow
The translation unit defines multiple small helpers `check_mm_fnmadd_ps`, `check_mm_fnmadd_pd`, `check_mm_fnmadd_sd`, `check_mm_fnmadd_ss`, `fma_test`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Headers/templates: `fma-check.h`, `x86intrin.h`, `m256-check.h`
- Compiler options: `-O2 -mfma`
- Target gating: `/* { dg-require-effective-target fma } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- It exercises x86-specific interfaces such as `_mm_fnmadd_ps`, `_mm_fnmadd_pd`, `_mm_fnmadd_sd`, `_mm_fnmadd_ss`, coupling the test to backend builtin or intrinsic support.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.

## Test/Build Signals
- Harness mode: `run`
- Primary options: `-O2 -mfma`
- Effective-target requirements: `/* { dg-require-effective-target fma } */`
