# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-i64gatherd256-4.c

## Purpose
Runtime correctness test for `i64gatherd256` that computes expected results in scalar code and aborts on any mismatch with the generated AVX/AVX10.2/AVX2 operations.

## Important APIs/Data Structures
Defined functions: compute_i64gatherps256, avx2_test. Key intrinsics or builtin entry points: _mm256_mask_i64gather_epi32. File-scope data used by the test: static void, int i, else, r[i] = src[i], void static, union256i_q idx, union128i_d res, src, mask, int s1[4], res_ref[4] = { 0 }, and 3 more.

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test. A helper routine computes the reference result in scalar C so the `TEST` or `avx2_test` body can compare the vectorized result against known-good data. The main test path then executes the intrinsic or vector expression variants named in the file and checks the result immediately, typically with union-based comparators plus `abort()` on mismatch. Masked and mask-zero forms are exercised separately when present, so the control flow validates both lane computation and inactive-lane preservation/zeroing semantics.

## Dependencies
Headers or reused sources: string.h, avx2-check.h. Target/build options are driven by DejaGNU directives such as `dg-options "-O2 -mavx2" `. Execution is gated by effective-target checks: dg-require-effective-target avx2 .

## Integration Points
Local integration points include avx2-check.h, which connect this file to GCC testsuite helpers, companion wrappers, or reused test bodies. The source also integrates directly with the x86 intrinsic interface through calls such as _mm256_mask_i64gather_epi32.

## Risks
Masked variants add lane-state risk because the test must distinguish newly computed lanes from lanes that should be merged from the destination or zeroed. This test depends on optimizer pattern recognition, so tuning changes, alias analysis differences, or missed vectorization can flip a pass into a failure without any frontend change.

## Test/Build Signals
- `dg-do run `
- `dg-require-effective-target avx2 `
- `dg-options "-O2 -mavx2" `
