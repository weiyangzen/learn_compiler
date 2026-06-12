# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpternlogq-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpternlogq-3.c` enumerates boolean vector expressions over three operands so GCC can fold them into `vpternlogd`/`vpternlogq`-shaped logic instead of emitting longer instruction sequences.

## Important APIs/data structures
Defined functions: foo2. Vector and mask types referenced: __m256i. The core data structure is a 128-bit vector typedef whose lane-wise bitwise operators let the optimizer match ternary truth-table patterns.

## Control flow
There is no runtime path. The file is a flat catalogue of tiny functions, each returning one boolean expression variant over `a`, `b`, and `c`; GCC optimization is expected to canonicalize these formulas into ternary-logic instructions during compilation.

## Dependencies
Direct includes: <immintrin.h>. Required compiler options: -O2 -march=x86-64-v4.

## Integration points
Its main compiler-facing integration point is `<immintrin.h>`, which exposes the Intel intrinsic surface GCC must lower.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -O2 -march=x86-64-v4.
