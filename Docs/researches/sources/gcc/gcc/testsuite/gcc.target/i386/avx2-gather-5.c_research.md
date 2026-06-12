# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-gather-5.c

## Purpose
Runtime correctness test for `gather` that computes expected results in scalar code and aborts on any mismatch with the generated AVX/AVX10.2/AVX2 operations.

## Important APIs/Data Structures
Defined functions: foo, avx2_test. File-scope data used by the test: float vf1[N+16], vf2[N], vf3[N], int k[N], int i, float f, f = vf1[k[i]], else, f = 7.0f, vf2[i] = f, and 4 more.

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test.

## Dependencies
Headers or reused sources: avx2-check.h. Target/build options are driven by DejaGNU directives such as `dg-options "-O3 -mavx2 -fno-common -mtune=skylake" `. Execution is gated by effective-target checks: dg-require-effective-target avx2 .

## Integration Points
Local integration points include avx2-check.h, which connect this file to GCC testsuite helpers, companion wrappers, or reused test bodies.

## Risks
This test depends on optimizer pattern recognition, so tuning changes, alias analysis differences, or missed vectorization can flip a pass into a failure without any frontend change.

## Test/Build Signals
- `dg-do run `
- `dg-require-effective-target avx2 `
- `dg-options "-O3 -mavx2 -fno-common -mtune=skylake" `
