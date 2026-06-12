# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-storeu2-m128i-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-storeu2-m128i-1.c` is a compile-focused AVX/i386 testsuite case for storeu2 m128i 1; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Local entry points/helpers: foo. Primary intrinsic surface: _mm256_storeu2_m128i. Key vector/scalar types: __m256i.

## Control Flow
Control flow is mostly static: GCC compiles the helper functions, then the DejaGnu post-pass matches assembler output against regex directives to confirm the expected AVX mnemonic selection.

## Dependencies
Includes: <immintrin.h>. Compiler options under test: "-O2 -mavx".

## Integration Points
Its observable integration with the backend is the emitted assembler stream, which the dg-final regexes treat as the contract between front-end intrinsics and x86 pattern selection.

## Risks
Assembler regexes are brittle against benign spelling, scheduling, or register-allocation changes, so backend churn can create noisy failures without a semantic regression.

## Test/Build Signals
`dg-do` modes: compile. `dg-options`: "-O2 -mavx". Post-build checks: scan-assembler=2.
