# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/vect-early-break-cbranch_14.c

Observed source facts: functions/macros include `DEFINE_TEST_FUNC, __attribute__, while, NAME, f1, f2, f3, f4` and `N, TYPE, FMT, DEFINE_TEST_FUNC, RESET_ARRAYS, CHECK_EQ, CHECK_RANGE_EQ, str`. Target/build context: dg-options "-Ofast --param aarch64-autovec-preference=asimd-only" ; dg-require-effective-target lp64 .

## Purpose
This test exercises AArch64 loop vectorization for loops that update `b[i]` and may terminate early on a per-element comparison against zero. In `vect-early-break-cbranch_14.c`, the active element type is `double` and the nominal trip count constant is `640`.

## Important APIs/Data Structures
The file uses global arrays `a` and `b` as the observable state, small helper macros such as `DEFINE_TEST_FUNC`, `RESET_ARRAYS`, `CHECK_EQ`, and `CHECK_RANGE_EQ`, and GCC test directives to force a specific autovectorization mode. Functions are typically marked `noipa` so the vectorizer sees stable loop bodies and the harness can attribute failures to the exact test function. It also uses `__builtin_isunordered`/`__builtin_isnan` to model unordered floating-point breaks.

## Control Flow
Each generated test loop iterates from index 0 upward, performs `b[i] += a[i]`, then evaluates a break condition. The run-style variants reset the arrays, invoke each test function, and validate whether only the expected prefix of `b` changed; the compile-only variant relies on embedded assembly regexes instead of runtime checks. This file includes an additional unordered branch case that breaks on NaN-like inputs.

## Dependencies
The test depends on GCC dejagnu directives, the AArch64 back end, and standard headers used for diagnostics (`stdio.h`) or floating-point helpers (`math.h`). It does not depend on the wider project beyond the listed file and the GCC testsuite runner.

## Integration Points
The main integration point is the AArch64 vectorizer and code generator. The autovectorization preference in the test options steers the compiler toward SVE-only or ASIMD-only code paths, while the final scan or runtime checks validate that early-exit semantics remain correct after lowering.

## Risks
These tests are sensitive to backend control-flow reshaping, predicate generation, and floating-point mode changes. Incorrect vector early-break handling can silently overrun the logical stop point, and the floating-point variants are especially exposed to NaN/unordered corner cases and `-Ofast` behavior.

## Test/Build Signals

