# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-test.h

## Purpose
Check reciprocal estimate functions for accuracy. This file participates in the reciprocal-estimate accuracy suite, where templates are specialized for float and double data sets.

## Important APIs/Data Structures
Defined functions: main. Builtin surface: __builtin_abs, __builtin_fabs, __builtin_fabsf, __builtin_fmax, __builtin_fmaxf, __builtin_fmin, __builtin_fminf, __builtin_imaxabs, __builtin_sqrt, __builtin_sqrtf. Type or vector aliases appear in 3 typedef declaration(s), shaping the exact operand modes under test. Preprocessor controls include UNUM64, UNUM64, TNAME2, TNAME, TYPE, NAME, UNS_TYPE, UNS_ABS, EXP_SIZE, MAN_SIZE, and 30 more.

## Control Flow
Execution is centered in `main`, which performs setup, triggers the operation under test, and exits successfully only when expectations hold.

## Dependencies
Listed-source dependencies: sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-test2.h, sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-test2.h. Harness dependencies: No explicit DejaGNU directives parsed from the file-local comments..

## Integration Points
This header integrates into the listed test slice by being included from sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-6.c, sources/gcc/gcc/testsuite/gcc.target/powerpc/recip-7.c.

## Risks
Runtime validation fails hard via `abort`, so even small semantic drift in folding or instruction selection will surface immediately.

## Test/Build Signals
Build/test signals come from these directives: No explicit DejaGNU directives parsed from the file-local comments.. Runtime signal is a clean process exit; failures normally route through `abort`, a nonzero return, or explicit diagnostics before termination.

