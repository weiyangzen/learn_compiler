# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-complex-constraints.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-complex-constraints.c` is a compile-only AVX512-FP16 intrinsic/codegen test that wraps one or more half-precision APIs and uses assembler scans to pin down the exact instruction form GCC should emit.

## Important APIs/data structures
Defined functions: avx512f_test. Intrinsics/builtins under test: _mm512_fmul_pch, _mm512_fmadd_pch, _mm_fmul_sch, _mm_fmadd_sch. Vector and mask types referenced: __m512h, __m128h.

## Control flow
Control flow is deliberately minimal: a wrapper function performs one or more intrinsic/builtin calls and stores the result. The real pass/fail decision happens after compilation through dg-final assembler pattern checks such as vfmulcph\[ \\t\]+\[^\{\n\]*%zmm1+\[^\n\r]*%zmm0+\[^\n\r]*%zmm0+(?:\n|\[ \\t\]+#), vfmaddcph\[ \\t\]+\[^\{\n\]*%zmm0+\[^\n\r]*%zmm0+\[^\n\r]*%zmm0+(?:\n|\[ \\t\]+#), vfmulcsh\[ \\t\]+\[^\{\n\]*%xmm1+\[^\n\r]*%xmm0+\[^\n\r]*%xmm0+(?:\n|\[ \\t\]+#), vfmaddcsh\[ \\t\]+\[^\{\n\]*%xmm0+\[^\n\r]*%xmm0+\[^\n\r]*%xmm0+(?:\n|\[ \\t\]+#), and 4 more.

## Dependencies
Direct includes: <immintrin.h>. Required compiler options: -mavx512fp16 -O2.

## Integration points
Its main compiler-facing integration point is `<immintrin.h>`, which exposes the Intel intrinsic surface GCC must lower. It exercises backend builtin expansion for _mm512_fmul_pch, _mm512_fmadd_pch, _mm_fmul_sch, _mm_fmadd_sch. The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures. Use of `volatile` intentionally suppresses some optimizations; backend changes that alter how volatility interacts with intrinsic expansion can shift the generated code shape.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -mavx512fp16 -O2. Assembler checks present: 8.
