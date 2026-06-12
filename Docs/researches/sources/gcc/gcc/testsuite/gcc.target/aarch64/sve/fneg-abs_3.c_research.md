# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fneg-abs_3.c

## Purpose
Covers recognition of `-abs(x)` idioms in Neon and SVE code. The file ensures GCC combines negate-plus-absolute patterns into sign-bit or OR-based forms instead of emitting separate arithmetic steps.

## Important APIs/data structures
Visible helpers or generated entry points include f1, fabsf, f2, fabs. Header dependencies visible in the file are <arm_neon.h>, <math.h>. Important instruction mnemonics referenced by the checks are ld1w, orr, st1w, ld1d, st1d.

## Control flow
The file's executable logic is small and test-oriented: 2 `for` loop(s), function-body regex comments that describe the expected lowering. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <arm_neon.h>, <math.h>. `arm_neon.h` is used where the test crosses between Neon and SVE code generation.

## Integration points
Integration is mainly between the C test harness, the vectorizer or ACLE builtin expander, and the AArch64 SVE code generator that the final assembler checks observe.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O3". `dg-final` checks: 1 directive(s), including { dg-final { check-function-bodies "**" "" "" { target lp64 } } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
