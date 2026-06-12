# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-mpsadbw-2.c

## Purpose
Runtime correctness test for `mpsadbw` that computes expected results in scalar code and aborts on any mismatch with the generated AVX/AVX10.2/AVX2 operations.

## Important APIs/Data Structures
Defined functions: compute_mpsadbw, avx2_test. Key intrinsics or builtin entry points: _mm256_mpsadbw_epu8. File-scope data used by the test: static void, unsigned char s[4], int i, j, int offs1, offs2, s[i] = v2[offs2 + i], union256i_d val1, val2, val3[8], res[8], int tmp[8], unsigned char masks[8], and 33 more.

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test. A helper routine computes the reference result in scalar C so the `TEST` or `avx2_test` body can compare the vectorized result against known-good data. The main test path then executes the intrinsic or vector expression variants named in the file and checks the result immediately, typically with union-based comparators plus `abort()` on mismatch.

## Dependencies
Headers or reused sources: string.h, avx2-check.h. Target/build options are driven by DejaGNU directives such as `dg-options "-O2 -mavx2" `. Execution is gated by effective-target checks: dg-require-effective-target avx2 .

## Integration Points
Local integration points include avx2-check.h, which connect this file to GCC testsuite helpers, companion wrappers, or reused test bodies. The source also integrates directly with the x86 intrinsic interface through calls such as _mm256_mpsadbw_epu8.

## Risks
The main risk is regression drift between the expected narrow code pattern in the file and the backend implementation GCC currently chooses.

## Test/Build Signals
- `dg-do run `
- `dg-require-effective-target avx2 `
- `dg-options "-O2 -mavx2" `
