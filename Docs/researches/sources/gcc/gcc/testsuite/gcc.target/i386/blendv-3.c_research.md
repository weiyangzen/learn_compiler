# Research: sources/gcc/gcc/testsuite/gcc.target/i386/blendv-3.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises assembler pattern check. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `foo`, `foo1`, `foo2`, `foo4`, `foo5`, and `foo6`. Key builtins/intrinsics: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `_mm256_blendv_epi8`, `_mm256_blendv_pd`, `_mm256_blendv_ps`, `_mm_blendv_epi8`, `_mm_blendv_pd`, and `_mm_blendv_ps`. Important vector or mask types: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, and `__m256i`.

## Control Flow
The file flows through `foo`, `foo1`, `foo2`, `foo4`, and `foo5`. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Direct includes: `immintrin.h`. Key compiler flags come from DejaGnu options such as `"-mavx2 -O2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. Helper headers such as `immintrin.h` provide target gating, CPUID probes, or common support code used by multiple neighboring tests. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-mavx2 -O2"`. Final validation hooks include `{ scan-assembler-times {vp?blendv(?:b|p[sd])[ \t]*` and `{ scan-assembler-not {vpcmp`.
