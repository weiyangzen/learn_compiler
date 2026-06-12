# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vpconflictq-1.c

## Purpose
This is a compile-only GCC i386 AVX512VL testcase that exercises the `vpconflictq` code-generation path under the x86 intrinsic front end. The file drives lowering from C intrinsics to masked, zero-masked, or plain XMM/YMM instructions and uses DejaGNU assembler scans to check that the expected encoding family is emitted at `-O2`.

## Important APIs/Data Structures
Headers: `immintrin.h`. Module-scope data: `volatile __m256i s;`, `volatile __m256i res;`, `volatile __m128i s2;`, `volatile __m128i res2;`. Intrinsic entry points: `_mm256_conflict_epi64`, `_mm256_mask_conflict_epi64`, `_mm256_maskz_conflict_epi64`, `_mm_conflict_epi64`, `_mm_mask_conflict_epi64`, `_mm_maskz_conflict_epi64`. Functions declared in the file: `avx512vl_test`.

## Control Flow
`avx512vl_test` is a straight-line test entry point that performs `_mm256_conflict_epi64`, `_mm256_mask_conflict_epi64`, `_mm256_maskz_conflict_epi64`, `_mm_conflict_epi64`, `_mm_mask_conflict_epi64`, `_mm_maskz_conflict_epi64` with no branches so the optimizer and backend see a predictable instruction-selection pattern.

## Dependencies
Compiler flags come from `/* { dg-options "-mavx512vl -mavx512cd -O2" } */`. Source-level dependencies are limited to `immintrin.h`. Backend expectations are coupled to assembler spellings for `vpconflictq`.

## Integration Points
The file integrates with DejaGNU through its `dg-*` comments, so it is run by the GCC testsuite rather than by an ad hoc build script.

## Risks
Because this file is compile-only, it can miss semantic or execution bugs that still happen to produce the expected opcode family in assembly. `scan-assembler` regexes are sensitive to backend formatting and mnemonic selection, so harmless instruction scheduling or syntax changes can turn into testcase churn.

## Test/Build Signals
- Mode: `/* { dg-do compile } */`
- Options: `/* { dg-options "-mavx512vl -mavx512cd -O2" } */`
- Assembly checks: 6 `scan-assembler` or `scan-assembler-times` directive(s) covering `vpconflictq`.
- The executable probe surface is the small set of local test entry points: `avx512vl_test`.
