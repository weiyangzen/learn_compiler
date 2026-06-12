# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma4-nmaccXX.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses runtime checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `init_nmaccps`, `init_nmaccpd`, `check_nmaccps`, `check_nmaccpd`, `check_nmaccss`, `check_nmaccsd`, `fma4_test`
- Builtins/intrinsics touched: `_mm_nmacc_ps`, `_mm_nmacc_ss`, `_mm_nmacc_pd`, `_mm_nmacc_sd`
- Preprocessor surface: `NUM`
- Key data structures: arrays `x[NUM]`, `f[NUM * 4]`, `y[NUM]`, `d[NUM * 2]`
- Included files: `fma4-check.h`, `x86intrin.h`, `string.h`

## Control Flow
The translation unit defines multiple small helpers `init_nmaccps`, `init_nmaccpd`, `check_nmaccps`, `check_nmaccpd`, `check_nmaccss`, `check_nmaccsd`, `fma4_test`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Headers/templates: `fma4-check.h`, `x86intrin.h`, `string.h`
- Compiler options: `-O0 -mfma4`
- Target gating: `/* { dg-require-effective-target fma4 } */`
- Key macros/config: `NUM`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- It exercises x86-specific interfaces such as `_mm_nmacc_ps`, `_mm_nmacc_ss`, `_mm_nmacc_pd`, `_mm_nmacc_sd`, coupling the test to backend builtin or intrinsic support.

## Risks
- Runtime outcomes may depend on host CPU feature availability, library behavior, or floating-point environment details when the test is executed natively.

## Test/Build Signals
- Harness mode: `run`
- Primary options: `-O0 -mfma4`
- Effective-target requirements: `/* { dg-require-effective-target fma4 } */`
