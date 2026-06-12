# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-vnni-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-vnni-2.c` is a compile-focused AVX/i386 testsuite case for vnni 2; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Local entry points/helpers: __attribute__. Primary intrinsic surface: _mm256_dpbusd_epi32, _mm_dpbusd_epi32, _mm256_dpbusds_epi32, _mm_dpbusds_epi32, _mm256_dpwssd_epi32, _mm_dpwssd_epi32, _mm256_dpwssds_epi32, _mm_dpwssds_epi32. Key vector/scalar types: __m256i, __m128i.

## Control Flow
Control flow is mostly static: GCC compiles the helper functions, then the DejaGnu post-pass matches assembler output against regex directives to confirm the expected AVX mnemonic selection.

## Dependencies
Includes: <immintrin.h>. Compiler options under test: "-O2". Attributes affecting code generation: target("avxvnni".

## Integration Points
Its observable integration with the backend is the emitted assembler stream, which the dg-final regexes treat as the contract between front-end intrinsics and x86 pattern selection.

## Risks
Assembler regexes are brittle against benign spelling, scheduling, or register-allocation changes, so backend churn can create noisy failures without a semantic regression.

## Test/Build Signals
`dg-do` modes: compile. `dg-options`: "-O2". Post-build checks: scan-assembler=8, scan-assembler-times=8.
