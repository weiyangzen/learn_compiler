# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vrndscalepd-1.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `vrndscalepd`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `avx512vl_test`. Key builtins/intrinsics: `__m128d`, `__m256d`, `_mm256_ceil_pd`, `_mm256_floor_pd`, `_mm256_mask_roundscale_pd`, `_mm256_maskz_roundscale_pd`, `_mm256_roundscale_pd`, `_mm_ceil_pd`, `_mm_floor_pd`, `_mm_mask_roundscale_pd`, `_mm_maskz_roundscale_pd`, and `_mm_roundscale_pd`. Important vector or mask types: `__m128d` and `__m256d`.

## Control Flow
The file flows through `avx512vl_test`. The actual validation lives in `avx512vl_test`, which is typically reached through a helper harness or target gate. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `immintrin.h`. Key compiler flags come from DejaGnu options such as `"-mavx512vl -O2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `immintrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-mavx512vl -O2"`. Final validation hooks include `{ scan-assembler-times "vrndscalepd\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+(?:\n|\[ \\t\]+#)" 3`, `{ scan-assembler-times "vrndscalepd\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\{%k\[1-7\]\`, `{ scan-assembler-times "vrndscalepd\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\{%k\[1-7\]\`, and `{ scan-assembler-times "vrndscalepd\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 3`.
