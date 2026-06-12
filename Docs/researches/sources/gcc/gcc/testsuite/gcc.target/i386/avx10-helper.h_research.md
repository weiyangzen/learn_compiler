# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10-helper.h

## Purpose
- This header collects shared AVX10 helper macros, scalar conversion routines, and width-polymorphic intrinsic naming glue used by AVX10 tests.
- It reduces duplication across bf16/fp16 and multi-width tests by exposing conversion helpers and a single `INTRINSIC(NAME)` macro that follows `AVX512F_LEN`.

## Important APIs/data structures
- Preprocessor surface: AVX10_HELPER_INCLUDED, AVX10, AVX512FP16, AVX512BF16, NOINLINE, INTRINSIC.
- Named functions: convert_bf16_to_fp32, convert_fp32_to_bf16, convert_fp32_to_bf16_ne, scalef, getexp, rndscale, getmant.
- Intrinsics/builtins referenced: _mm_load_ss, _mm_scalef_ss, _mm_cvtss_f32, _mm_broadcastss_ps, _mm_getexp_ps, _mm_roundscale_ps, _mm_getmant_ps, _mm.
- Core helpers are `convert_bf16_to_fp32`, `convert_fp32_to_bf16`, `convert_fp32_to_bf16_ne`, `scalef`, `getexp`, `rndscale`, `getmant`, and the width-sensitive `INTRINSIC(NAME)` macro.

## Control flow
- Most helpers are leaf routines: they load scalar data into vector registers, invoke one intrinsic, and extract the scalar result, while the tail macro logic rebinds `INTRINSIC(NAME)` after include guards.

## Dependencies
- Direct includes: avx512f-helper.h, stdint.h.
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- The header is shared infrastructure for multiple AVX10 tests in `gcc.target/i386`, so changes here ripple across many otherwise independent regressions.

## Risks
- The main risk is regression drift between the intrinsic form being tested and the exact backend pattern the file expects GCC to emit.

## Test/build signals
- File variant: header.
