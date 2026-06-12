# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vnni-3.c

## Purpose
This is a compile-only GCC i386 AVX512VL testcase that exercises the `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds` code-generation path under the x86 intrinsic front end. The file drives lowering from C intrinsics to masked, zero-masked, or plain XMM/YMM instructions and uses DejaGNU assembler scans to check that the expected encoding family is emitted at `-O2`.

## Important APIs/Data Structures
Headers: `immintrin.h`. Module-scope data: `volatile __m256i x,y,z;`, `volatile __m128i x_,y_,z_;`. Intrinsic entry points: `_mm256_dpbusd_epi32`, `_mm_dpbusd_epi32`, `_mm256_dpbusds_epi32`, `_mm_dpbusds_epi32`, `_mm256_dpwssd_epi32`, `_mm_dpwssd_epi32`, `_mm256_dpwssds_epi32`, `_mm_dpwssds_epi32`. Functions declared in the file: `avxvnni_test`. The file also uses explicit register pinning or empty `asm volatile` barriers to keep chosen vector results live for final instruction selection checks.

## Control Flow
`avxvnni_test` is a straight-line test entry point that performs `_mm256_dpbusd_epi32`, `_mm_dpbusd_epi32`, `_mm256_dpbusds_epi32`, `_mm_dpbusds_epi32`, `_mm256_dpwssd_epi32`, `_mm_dpwssd_epi32`, `_mm256_dpwssds_epi32`, `_mm_dpwssds_epi32` with no branches so the optimizer and backend see a predictable instruction-selection pattern. Inline asm barriers prevent GCC from discarding or freely reshaping intermediate vector values, which makes the final scan-assembler expectations more stable.

## Dependencies
Compiler flags come from `/* { dg-options "-O2 -mavxvnni -mavx512vnni -mavx512vl" } */`. Source-level dependencies are limited to `immintrin.h`. Backend expectations are coupled to assembler spellings for `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds`.

## Integration Points
The file integrates with DejaGNU through its `dg-*` comments, so it is run by the GCC testsuite rather than by an ad hoc build script. Pinned-register inline asm ties the test to register allocation details, which is intentional because the file is asserting a very specific backend outcome.

## Risks
Because this file is compile-only, it can miss semantic or execution bugs that still happen to produce the expected opcode family in assembly. `scan-assembler` regexes are sensitive to backend formatting and mnemonic selection, so harmless instruction scheduling or syntax changes can turn into testcase churn. Explicit register naming makes the test more brittle across backend changes, but that brittleness is also what lets it check higher register numbers or specific encodings.

## Test/Build Signals
- Mode: `/* { dg-do compile { target { ! ia32 } } } */`
- Options: `/* { dg-options "-O2 -mavxvnni -mavx512vnni -mavx512vl" } */`
- Assembly checks: 8 `scan-assembler` or `scan-assembler-times` directive(s) covering `vpdpbusd`, `vpdpbusds`, `vpdpwssd`, `vpdpwssds`.
- The executable probe surface is the small set of local test entry points: `avxvnni_test`.
