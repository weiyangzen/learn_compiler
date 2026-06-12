# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-4.c

## Purpose
Compile or run test centered on builtin handling, especially __builtin_sqrt, __builtin_sqrtf. This file participates in the reciprocal-estimate accuracy suite, where templates are specialized for float and double data sets. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: vectorize_rsqrt_d, vectorize_rsqrt_f. Builtin surface: __builtin_sqrt, __builtin_sqrtf. Preprocessor controls include SIZE.

## Control Flow
Control flow is organized around helper routine(s) vectorize_rsqrt_d, vectorize_rsqrt_f; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended. The file contains 2 explicit loop construct(s), which signals repeated data-path processing such as vector walks, reciprocal checks, or exhaustive pattern instantiation.

## Dependencies
Harness dependencies: modes=compile { target { powerpc*-*-*; options=-O3 -ftree-vectorize -mrecip -ffast-math -mdejagnu-cpu=power7 -fno-unroll-loops; requires=powerpc_fprs; final_scans=8.

## Integration Points
The broader testsuite sees this file mainly through final scan directives rather than external callers; textual backend output is the integration boundary.

## Risks
Multiple exact scan assertions make the test brittle to benign instruction-selection churn, scheduling changes, or dump-format edits.

## Test/Build Signals
Build/test signals come from these directives: modes=compile { target { powerpc*-*-*; options=-O3 -ftree-vectorize -mrecip -ffast-math -mdejagnu-cpu=power7 -fno-unroll-loops; requires=powerpc_fprs; final_scans=8. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

