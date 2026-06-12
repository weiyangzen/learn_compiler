# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avxvnniint16-vpdpwuuds-2.c

## Purpose
This file is a run-time GCC i386 testsuite case that exercises runtime validation for _mm256_dpwuuds_avx_epi32. The substantive entry points are `CALC` and `TEST`.

## Important APIs/Data Structures
Functions defined here: `CALC` and `TEST`. Key builtins/intrinsics: `_mm256_dpwuuds_avx_epi32` and `_mm_dpwuuds_avx_epi32`. Important preprocessor knobs: `AVXVNNIINT16`, `CHECK` = `"avx-check.h"`, and `TEST` = `avx_test`.

## Control Flow
The file flows through `CALC` and `TEST`. Most failure paths terminate via `abort`/`__builtin_abort`, so any mismatch becomes an immediate test failure.

## Dependencies
Key compiler flags come from DejaGnu options such as `"-O2 -mavxvnniint16"`. Target availability depends on effective-target checks: `avxvnniint16`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated.

## Risks
Runtime coverage is feature-dependent, so unsupported hosts effectively skip the behavioral path and can hide regressions until suitable hardware is used.

## Test/Build Signals
Mode: `run`. Build flags: `"-O2 -mavxvnniint16"`. Execution/availability gates: `avxvnniint16`.
