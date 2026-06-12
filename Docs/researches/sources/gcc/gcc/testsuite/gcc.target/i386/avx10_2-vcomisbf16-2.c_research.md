# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-vcomisbf16-2.c

## Purpose
Runs a scalar AVX10.2 correctness check for `vcomisbf16`, usually comparing scalar intrinsic results against scalar SSE or C reference behavior.

## Important APIs/Data Structures
Defined functions: TEST. Key intrinsics or builtin entry points: _mm_comi_round_ss, _MM_FROUND_NO_EXC, _mm_comi, _sbh, _mm_load_ss, _CMP_EQ_OQ, _CMP_GE_OS, _CMP_GT_OS, _CMP_LT_OS, _CMP_LE_OS, and 1 more. Important types/macros visible in this file: AVX10_2, AVX10_SCALAR, SIZE_RES, CMP. File-scope data used by the test: void, int i, int res1, exp, struct, float x1, float x2, inputs[] =, float x = inputs[i].x1, and 1 more.

## Control Flow
The test initializes inputs in one or more loops, often materializing scalar reference data lane by lane before invoking the vector intrinsic or compiled expression under test. The main test path then executes the intrinsic or vector expression variants named in the file and checks the result immediately, typically with union-based comparators plus `abort()` on mismatch.

## Dependencies
Headers or reused sources: avx10-helper.h. Target/build options are driven by DejaGNU directives such as `dg-options "-O2 -march=x86-64-v3 -mavx10.2" `. Execution is gated by effective-target checks: dg-require-effective-target avx10_2 .

## Integration Points
Local integration points include avx10-helper.h, which connect this file to GCC testsuite helpers, companion wrappers, or reused test bodies. The source also integrates directly with the x86 intrinsic interface through calls such as _mm_comi_round_ss, _MM_FROUND_NO_EXC, _mm_comi, _sbh, _mm_load_ss, _CMP_EQ_OQ, and 5 more.

## Risks
Floating-point edge cases matter here: rounding mode, NaN handling, saturation behavior, and helper conversion routines must match the instruction semantics exactly or the reference comparison will drift.

## Test/Build Signals
- `dg-do run `
- `dg-options "-O2 -march=x86-64-v3 -mavx10.2" `
- `dg-require-effective-target avx10_2 `
