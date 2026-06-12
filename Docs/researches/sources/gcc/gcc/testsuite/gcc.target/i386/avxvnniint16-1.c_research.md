# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avxvnniint16-1.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `vpdpwusd`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `avxvnniint16_test`. Key builtins/intrinsics: `__m128i`, `__m256i`, `__mmask8`, `_mm256_dpwsud_avx_epi32`, `_mm256_dpwsud_epi32`, `_mm256_dpwsuds_avx_epi32`, `_mm256_dpwsuds_epi32`, `_mm256_dpwusd_avx_epi32`, `_mm256_dpwusd_epi32`, `_mm256_dpwusds_avx_epi32`, `_mm256_dpwusds_epi32`, and `_mm256_dpwuud_avx_epi32`. Important vector or mask types: `__m128i`, `__m256i`, and `__mmask8`.

## Control Flow
The file flows through `avxvnniint16_test`. The actual validation lives in `avxvnniint16_test`, which is typically reached through a helper harness or target gate. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `immintrin.h`. Key compiler flags come from DejaGnu options such as `"-mavxvnniint16 -O2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `immintrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-mavxvnniint16 -O2"`. Final validation hooks include `{ scan-assembler-times "vpdpwusd\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+(?:\n|\[ \\t\]+#)" 2`, `{ scan-assembler-times "vpdpwusd\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 2`, `{ scan-assembler-times "vpdpwusds\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+(?:\n|\[ \\t\]+#)" 2`, and `{ scan-assembler-times "vpdpwusds\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 2`.
