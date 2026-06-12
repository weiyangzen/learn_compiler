# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-ne-convert-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-ne-convert-1.c` is a compile-focused AVX/i386 testsuite case for ne convert 1; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Local entry points/helpers: avx_ne_convert_test. Primary intrinsic surface: _mm_bcstnebf16_ps, _mm256_bcstnebf16_ps, _mm_bcstnesh_ps, _mm256_bcstnesh_ps, _mm_cvtneebf16_ps, _mm256_cvtneebf16_ps, _mm_cvtneeph_ps, _mm256_cvtneeph_ps, and 6 more. Key vector/scalar types: __m128, __m256.

## Control Flow
Control flow is mostly static: GCC compiles the helper functions, then the DejaGnu post-pass matches assembler output against regex directives to confirm the expected AVX mnemonic selection.

## Dependencies
Includes: <immintrin.h>. Compiler options under test: "-mavxneconvert -O2 -fno-fuse-ops-with-volatile-access".

## Integration Points
Its observable integration with the backend is the emitted assembler stream, which the dg-final regexes treat as the contract between front-end intrinsics and x86 pattern selection.

## Risks
Assembler regexes are brittle against benign spelling, scheduling, or register-allocation changes, so backend churn can create noisy failures without a semantic regression.

## Test/Build Signals
`dg-do` modes: compile. `dg-options`: "-mavxneconvert -O2 -fno-fuse-ops-with-volatile-access". Post-build checks: scan-assembler=14, scan-assembler-times=14.
