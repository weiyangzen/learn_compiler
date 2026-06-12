# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx-vextractf128-256-5.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx-vextractf128-256-5.c` is a compile-focused AVX/i386 testsuite case for vextractf128 256 5; it mainly validates that GCC accepts the source under the specified ISA flags and emits or avoids specific instructions.

## Important APIs/Data Structures
Local entry points/helpers: foo. Primary intrinsic surface: _mm256_extractf128_pd. Key vector/scalar types: __m128d.

## Control Flow
Control flow is lightweight and stays inside helper functions such as foo; the significant behavior is whether the file compiles successfully under the requested ISA options.

## Dependencies
Includes: <immintrin.h>. Compiler options under test: "-O2 -mavx512f". Effective-target gates: avx512f.

## Integration Points
Its observable integration with the backend is the emitted assembler stream, which the dg-final regexes treat as the contract between front-end intrinsics and x86 pattern selection.

## Risks
The main risk is backend drift: intrinsic lowering, immediate handling, or instruction selection may change while the test still assumes one narrow encoding pattern.

## Test/Build Signals
`dg-do` modes: assemble target ! ia32. `dg-require-effective-target` gates: avx512f. `dg-options`: "-O2 -mavx512f". Post-build checks: dg-warning=1.
