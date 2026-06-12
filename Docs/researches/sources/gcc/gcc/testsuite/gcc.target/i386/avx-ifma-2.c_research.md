# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-ifma-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-ifma-2.c` is a compile-focused AVX/i386 testsuite case for ifma 2; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Local entry points/helpers: __attribute__. Primary intrinsic surface: _mm256_madd52hi_epu64, _mm256_madd52lo_epu64, _mm_madd52hi_epu64, _mm_madd52lo_epu64. Key vector/scalar types: __m256i, __m128i.

## Control Flow
Control flow is mostly static: GCC compiles the helper functions, then the DejaGnu post-pass matches assembler output against regex directives to confirm the expected AVX mnemonic selection.

## Dependencies
Includes: <immintrin.h>. Compiler options under test: "-O2". Attributes affecting code generation: target("avxifma".

## Integration Points
Its observable integration with the backend is the emitted assembler stream, which the dg-final regexes treat as the contract between front-end intrinsics and x86 pattern selection.

## Risks
Assembler regexes are brittle against benign spelling, scheduling, or register-allocation changes, so backend churn can create noisy failures without a semantic regression.

## Test/Build Signals
`dg-do` modes: compile. `dg-options`: "-O2". Post-build checks: scan-assembler=4, scan-assembler-times=4.
