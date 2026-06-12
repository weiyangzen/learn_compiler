# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vpshldv-1.c

## Purpose
This is a compile-only GCC i386 AVX512VL testcase that exercises the `vpshldvw`, `vpshldvd`, `vpshldvq` code-generation path under the x86 intrinsic front end. The file drives lowering from C intrinsics to masked, zero-masked, or plain XMM/YMM instructions and uses DejaGNU assembler scans to check that the expected encoding family is emitted at `-O2`.

## Important APIs/Data Structures
Headers: `immintrin.h`. Module-scope data: `volatile __m256i x,y,z;`, `volatile __m128i x_,y_,z_;`, `volatile __mmask32 m;`. Intrinsic entry points: `_mm256_shldv_epi16`, `_mm256_mask_shldv_epi16`, `_mm256_maskz_shldv_epi16`, `_mm256_shldv_epi32`, `_mm256_mask_shldv_epi32`, `_mm256_maskz_shldv_epi32`, `_mm256_shldv_epi64`, `_mm256_mask_shldv_epi64`, `_mm256_maskz_shldv_epi64`, `_mm_shldv_epi16`, `_mm_mask_shldv_epi16`, `_mm_maskz_shldv_epi16`, and related forms. Functions declared in the file: `avx512f_test`.

## Control Flow
`avx512f_test` is a straight-line test entry point that performs `_mm256_shldv_epi16`, `_mm256_mask_shldv_epi16`, `_mm256_maskz_shldv_epi16`, `_mm256_shldv_epi32`, `_mm256_mask_shldv_epi32`, `_mm256_maskz_shldv_epi32`, `_mm256_shldv_epi64`, `_mm256_mask_shldv_epi64`, and related intrinsic calls with no branches so the optimizer and backend see a predictable instruction-selection pattern.

## Dependencies
Compiler flags come from `/* { dg-options "-mavx512vl -mavx512vbmi2 -O2" } */`. Source-level dependencies are limited to `immintrin.h`. Backend expectations are coupled to assembler spellings for `vpshldvw`, `vpshldvd`, `vpshldvq`.

## Integration Points
The file integrates with DejaGNU through its `dg-*` comments, so it is run by the GCC testsuite rather than by an ad hoc build script.

## Risks
Because this file is compile-only, it can miss semantic or execution bugs that still happen to produce the expected opcode family in assembly. `scan-assembler` regexes are sensitive to backend formatting and mnemonic selection, so harmless instruction scheduling or syntax changes can turn into testcase churn.

## Test/Build Signals
- Mode: `/* { dg-do compile } */`
- Options: `/* { dg-options "-mavx512vl -mavx512vbmi2 -O2" } */`
- Assembly checks: 18 `scan-assembler` or `scan-assembler-times` directive(s) covering `vpshldvw`, `vpshldvd`, `vpshldvq`.
- The executable probe surface is the small set of local test entry points: `avx512f_test`.
