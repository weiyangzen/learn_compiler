# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avxvnniint8-1.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises code-generation check for `vpdpbssd`. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `avxvnniint8_test`. Key builtins/intrinsics: `__m128i`, `__m256i`, `__mmask8`, `_mm256_dpbssd_epi32`, `_mm256_dpbssds_epi32`, `_mm256_dpbsud_epi32`, `_mm256_dpbsuds_epi32`, `_mm256_dpbuud_epi32`, `_mm256_dpbuuds_epi32`, `_mm_dpbssd_epi32`, `_mm_dpbssds_epi32`, and `_mm_dpbsud_epi32`. Important vector or mask types: `__m128i`, `__m256i`, and `__mmask8`.

## Control Flow
The file flows through `avxvnniint8_test`. The actual validation lives in `avxvnniint8_test`, which is typically reached through a helper harness or target gate. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `immintrin.h`. Key compiler flags come from DejaGnu options such as `"-mavxvnniint8 -O2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `immintrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-mavxvnniint8 -O2"`. Final validation hooks include `{ scan-assembler-times "vpdpbssd\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+(?:\n|\[ \\t\]+#)" 1`, `{ scan-assembler-times "vpdpbssd\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 1`, `{ scan-assembler-times "vpdpbssds\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+\[^\n\r]*%ymm\[0-9\]+(?:\n|\[ \\t\]+#)" 1`, and `{ scan-assembler-times "vpdpbssds\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 1`.
