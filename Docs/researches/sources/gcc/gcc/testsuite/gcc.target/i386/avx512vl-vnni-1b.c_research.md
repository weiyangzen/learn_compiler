# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vnni-1b.c

## Purpose
This is a compile-only GCC i386 AVX512VL testcase that exercises the `vex`, `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds` code-generation path under the x86 intrinsic front end. The file drives lowering from C intrinsics to masked, zero-masked, or plain XMM/YMM instructions and uses DejaGNU assembler scans to check that the expected encoding family is emitted at `-O2`.

## Important APIs/Data Structures
Headers: `immintrin.h`. Module-scope data: `volatile __m256i x,y,z;`, `volatile __m128i x_,y_,z_;`, `volatile __mmask32 m;`. Intrinsic entry points: `_mm256_dpbusd_epi32`, `_mm256_mask_dpbusd_epi32`, `_mm256_maskz_dpbusd_epi32`, `_mm_dpbusd_epi32`, `_mm_mask_dpbusd_epi32`, `_mm_maskz_dpbusd_epi32`, `_mm256_dpbusds_epi32`, `_mm256_mask_dpbusds_epi32`, `_mm256_maskz_dpbusds_epi32`, `_mm_dpbusds_epi32`, `_mm_mask_dpbusds_epi32`, `_mm_maskz_dpbusds_epi32`, and related forms. Functions declared in the file: `avx512f_test`.

## Control Flow
`avx512f_test` is a straight-line test entry point that performs `_mm256_dpbusd_epi32`, `_mm256_mask_dpbusd_epi32`, `_mm256_maskz_dpbusd_epi32`, `_mm_dpbusd_epi32`, `_mm_mask_dpbusd_epi32`, `_mm_maskz_dpbusd_epi32`, `_mm256_dpbusds_epi32`, `_mm256_mask_dpbusds_epi32`, and related intrinsic calls with no branches so the optimizer and backend see a predictable instruction-selection pattern.

## Dependencies
Compiler flags come from `/* { dg-options "-mavx512vl -mavx512vnni -mavx512bw -mavxvnni -O2" } */`. Source-level dependencies are limited to `immintrin.h`. Backend expectations are coupled to assembler spellings for `vex`, `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds`.

## Integration Points
The file integrates with DejaGNU through its `dg-*` comments, so it is run by the GCC testsuite rather than by an ad hoc build script.

## Risks
Because this file is compile-only, it can miss semantic or execution bugs that still happen to produce the expected opcode family in assembly. `scan-assembler` regexes are sensitive to backend formatting and mnemonic selection, so harmless instruction scheduling or syntax changes can turn into testcase churn.

## Test/Build Signals
- Mode: `/* { dg-do compile } */`
- Options: `/* { dg-options "-mavx512vl -mavx512vnni -mavx512bw -mavxvnni -O2" } */`
- Assembly checks: 24 `scan-assembler` or `scan-assembler-times` directive(s) covering `vex`, `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds`.
- The executable probe surface is the small set of local test entry points: `avx512f_test`.
