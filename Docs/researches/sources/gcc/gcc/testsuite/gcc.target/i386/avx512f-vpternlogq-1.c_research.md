# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpternlogq-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpternlogq-1.c` enumerates boolean vector expressions over three operands so GCC can fold them into `vpternlogd`/`vpternlogq`-shaped logic instead of emitting longer instruction sequences.

## Important APIs/data structures
Defined functions: avx512f_test. Intrinsics/builtins under test: _mm512_ternarylogic_epi64, _mm512_mask_ternarylogic_epi64, _mm512_maskz_ternarylogic_epi64. Vector and mask types referenced: __m512i, __mmask8. The core data structure is a 128-bit vector typedef whose lane-wise bitwise operators let the optimizer match ternary truth-table patterns.

## Control flow
There is no runtime path. The file is a flat catalogue of tiny functions, each returning one boolean expression variant over `a`, `b`, and `c`; GCC optimization is expected to canonicalize these formulas into ternary-logic instructions during compilation.

## Dependencies
Direct includes: <immintrin.h>. Required compiler options: -mavx512f -O2.

## Integration points
Its main compiler-facing integration point is `<immintrin.h>`, which exposes the Intel intrinsic surface GCC must lower. It exercises backend builtin expansion for _mm512_ternarylogic_epi64, _mm512_mask_ternarylogic_epi64, _mm512_maskz_ternarylogic_epi64. The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures. Use of `volatile` intentionally suppresses some optimizations; backend changes that alter how volatility interacts with intrinsic expansion can shift the generated code shape.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -mavx512f -O2. Assembler checks present: 4.
