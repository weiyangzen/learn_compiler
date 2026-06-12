# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfnmadd_s.c

## Purpose
This file is a GCC LASX correctness test for the single-precision fused negative multiply-add family. It validates `__lasx_xvfnmadd_s` first and then `__lasx_xvfnmsub_s`, using hand-written lane bit patterns and exact expected results. The test is aimed at catching backend codegen or intrinsic semantic mismatches on LoongArch targets compiled with `-mlasx`.

## Important APIs/Data Structures
- `__lasx_xvfnmadd_s(__m256, __m256, __m256)` and `__lasx_xvfnmsub_s(__m256, __m256, __m256)` are the core APIs under test.
- `__m256` is the main data structure. Inputs and expected outputs are populated by writing 32-bit words through casts like `*((int *)&__m256_op0[i])`.
- `ASSERTEQ_32(__LINE__, expected, actual)` is the validation hook used after each intrinsic call.
- The file also declares `__m256i` and `__m256d` temporaries plus scalar scratch variables, but most of them are unused template baggage.

## Control Flow
`main` is a straight-line list of test cases. Each case:
1. Writes all eight 32-bit lanes of three operand vectors.
2. Writes all eight expected-result lanes.
3. Calls the LASX intrinsic.
4. Checks exact per-lane equality.

The first half of the file exercises `xvfnmadd_s`; the second half switches to `xvfnmsub_s`. There are no loops or branches in the test logic itself.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu directive: `/* { dg-options "-mlasx -w -fno-strict-aliasing" } */`

## Integration Points
This file plugs into GCC's LoongArch target testsuite. It depends on LASX intrinsic declarations from `lasxintrin.h`, on the shared SIMD assertion helper, and on DejaGnu honoring the file-local compile options. Its value is in backend validation rather than reusable library behavior.

## Risks
- The test uses aggressive pointer punning into vector objects; correctness depends on the intended testsuite environment and `-fno-strict-aliasing`.
- Most values are raw IEEE-754 bit patterns rather than named floats, so maintenance is difficult.
- Coverage is broad on special values such as signed zero, NaN-like payloads, denorm-looking patterns, and mixed-sign operands, but it is still example-based rather than exhaustive.

## Test/Build Signals
- Build signal: the file must compile for LoongArch with LASX enabled.
- Runtime signal: every case must match bit-exact 32-bit lane expectations.
- Behavioral emphasis: special-case propagation matters; several cases clearly target zeros, sign-bit behavior, and NaN propagation rather than ordinary arithmetic alone.
