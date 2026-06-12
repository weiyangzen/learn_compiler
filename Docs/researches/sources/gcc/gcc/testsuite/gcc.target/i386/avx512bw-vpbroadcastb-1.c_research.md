# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bw-vpbroadcastb-1.c

## Purpose
This file is a compile-only encoding test that verifies GCC emits the expected AVX-512BW instruction forms and masking variants in assembly. The main surface area is `_mm256_mask_broadcastb_epi8` and related intrinsics.

## Important APIs/Data Structures
- Mask types/macros in play: `__mmask16`, `__mmask32`, `__mmask64`.
- Defined functions: `avx512bw_test`.
- Key intrinsics: `_mm256_mask_broadcastb_epi8`, `_mm256_mask_set1_epi8`, `_mm256_maskz_broadcastb_epi8`, `_mm256_maskz_set1_epi8`, `_mm512_broadcastb_epi8`, `_mm512_mask_broadcastb_epi8`, `_mm512_mask_set1_epi8`, `_mm512_maskz_broadcastb_epi8`, `_mm512_maskz_set1_epi8`, `_mm512_set1_epi8`, `_mm_mask_broadcastb_epi8`, `_mm_mask_set1_epi8`, ....

## Control Flow
- The synthetic test entrypoint performs intrinsic calls on volatile operands so GCC must materialize the requested instruction forms instead of optimizing them away.
- The implementation is mostly straight-line code with no dynamic control flow beyond returns.
- After code generation, DejaGnu matches the emitted assembly against explicit regex patterns so encoding shape is part of the observable behavior.

## Dependencies
- `<immintrin.h>` for AVX-512BW/AVX-512VL intrinsic declarations

## Integration Points
- Compiler integration depends on the requested options: `-mavx512bw -mavx512vl -O2`.
- The test crosses the frontend/backend boundary through masked intrinsic builtins, so it exercises both header definitions and EVEX predicate lowering.
- Successful integration is judged by compilation artifacts, dump output, or assembler acceptance rather than by runtime execution.

## Risks
- The main risk is brittle instruction selection: GCC could still compute the right value while regressing to a different opcode, extra move, or missing mask form that this test is meant to catch.
- Broadcast and lane-insert patterns are sensitive to constant folding and scalar-to-vector promotion choices in the middle end.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-mavx512bw -mavx512vl -O2`.
- Post-build checks: assembler-times: `vpbroadcastb\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#)`; assembler-times: `vpbroadcastb\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)`; assembler-times: `vpbroadcastb\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#)`; assembler-times: `vpbroadcastb\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)`; assembler-times: `vpbroadcastb\[ \\t\]+\[^\{\n\]*%ymm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#)`; assembler-times: `vpbroadcastb\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)`; additional scan directives omitted for brevity.
