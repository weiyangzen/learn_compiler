# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vsqrtpd-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vsqrtpd-1.c` is a compile-only AVX-512 intrinsic test. It calls _mm512_sqrt_pd, _mm512_mask_sqrt_pd, _mm512_maskz_sqrt_pd, and 3 more and relies on final assembler scans to prove GCC selected the intended EVEX instruction encoding.

## Important APIs/data structures
Defined functions: avx512f_test. Intrinsics/builtins under test: _mm512_sqrt_pd, _mm512_mask_sqrt_pd, _mm512_maskz_sqrt_pd, _mm512_sqrt_round_pd, _mm512_mask_sqrt_round_pd, _mm512_maskz_sqrt_round_pd. Vector and mask types referenced: __m512d, __mmask8.

## Control flow
Control flow is deliberately minimal: a wrapper function performs one or more intrinsic/builtin calls and stores the result. The real pass/fail decision happens after compilation through dg-final assembler pattern checks such as vsqrtpd\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#), vsqrtpd\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#), vsqrtpd\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#), vsqrtpd\[ \\t\]+\[^\n\]*\{rn-sae\}\[^\{\n\]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#), and 8 more.

## Dependencies
Direct includes: <immintrin.h>. Required compiler options: -mavx512f -O2.

## Integration points
Its main compiler-facing integration point is `<immintrin.h>`, which exposes the Intel intrinsic surface GCC must lower. It exercises backend builtin expansion for _mm512_sqrt_pd, _mm512_mask_sqrt_pd, _mm512_maskz_sqrt_pd, _mm512_sqrt_round_pd, _mm512_mask_sqrt_round_pd, and 1 more. The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures. Use of `volatile` intentionally suppresses some optimizations; backend changes that alter how volatility interacts with intrinsic expansion can shift the generated code shape.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -mavx512f -O2. Assembler checks present: 12.
