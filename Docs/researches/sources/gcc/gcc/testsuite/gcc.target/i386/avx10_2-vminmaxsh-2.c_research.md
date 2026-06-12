# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-vminmaxsh-2.c

## Purpose
Runs a scalar AVX10.2 correctness check for `vminmaxsh`, usually comparing scalar intrinsic results against scalar SSE or C reference behavior.

## Important APIs/Data Structures
Defined functions: CALC, TEST. Key intrinsics or builtin entry points: _Float16. Important types/macros visible in this file: AVX10_2, AVX10_SCALAR, SIZE. File-scope data used by the test: void static, r[i] = s1[i], void, int i, sign, MASK_TYPE mask = MASK_VALUE, _Float16 res_ref[SIZE].

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test. A helper routine computes the reference result in scalar C so the `TEST` or `avx2_test` body can compare the vectorized result against known-good data. The main test path then executes the intrinsic or vector expression variants named in the file and checks the result immediately, typically with union-based comparators plus `abort()` on mismatch.

## Dependencies
Headers or reused sources: avx10-helper.h, stdbool.h, avx10-minmax-helper.h, avx512f-mask-type.h. Target/build options are driven by DejaGNU directives such as `dg-options "-fsignaling-nans -mfpmath=sse -O2 -march=x86-64-v3 -mavx10.2" `. Execution is gated by effective-target checks: dg-require-effective-target avx10_2 .

## Integration Points
Local integration points include avx10-helper.h, avx10-minmax-helper.h, avx512f-mask-type.h, which connect this file to GCC testsuite helpers, companion wrappers, or reused test bodies. The source also integrates directly with the x86 intrinsic interface through calls such as _Float16.

## Risks
Floating-point edge cases matter here: rounding mode, NaN handling, saturation behavior, and helper conversion routines must match the instruction semantics exactly or the reference comparison will drift. Masked variants add lane-state risk because the test must distinguish newly computed lanes from lanes that should be merged from the destination or zeroed.

## Test/Build Signals
- `dg-do run `
- `dg-options "-fsignaling-nans -mfpmath=sse -O2 -march=x86-64-v3 -mavx10.2" `
- `dg-require-effective-target avx10_2 `
