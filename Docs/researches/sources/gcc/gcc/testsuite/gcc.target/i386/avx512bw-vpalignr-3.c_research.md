# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bw-vpalignr-3.c

## Purpose
This file is a compile-only encoding test that verifies GCC emits the expected AVX-512BW instruction forms and masking variants in assembly. The main surface area is `_mm256_alignr_epi8` and related intrinsics.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`.
- Key intrinsics: `_mm256_alignr_epi8`, `_mm_alignr_epi8`.

## Control Flow
- Control enters through `f1`, `f2`, each of which is a small kernel designed to trigger one lowering path.
- The implementation is mostly straight-line code with no dynamic control flow beyond returns.
- After code generation, DejaGnu matches the emitted assembly against explicit regex patterns so encoding shape is part of the observable behavior.

## Dependencies
- The file depends mainly on GCC vector extensions, DejaGnu directives, and the AVX-512BW-enabled compiler configuration requested in the header comments.

## Integration Points
- Compiler integration depends on the requested options: `-O2 -mavx512vl -mavx512bw`.
- Successful integration is judged by compilation artifacts, dump output, or assembler acceptance rather than by runtime execution.

## Risks
- The main risk is brittle instruction selection: GCC could still compute the right value while regressing to a different opcode, extra move, or missing mask form that this test is meant to catch.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2 -mavx512vl -mavx512bw`.
- Post-build checks: assembler: `vpalignr\[^\n\r]*xmm1\[67]\[^\n\r]*xmm1\[67]\[^\n\r]*xmm1\[67]`; assembler: `vpalignr\[^\n\r]*ymm1\[67]\[^\n\r]*ymm1\[67]\[^\n\r]*ymm1\[67]`.
