# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vsqrtsd-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vsqrtsd-1.c` is a compile-only AVX-512 intrinsic test. It calls _mm_sqrt_round_sd, _mm_mask_sqrt_round_sd, _mm_maskz_sqrt_round_sd, and 2 more and relies on final assembler scans to prove GCC selected the intended EVEX instruction encoding.

## Important APIs/data structures
Defined functions: avx512f_test. Intrinsics/builtins under test: _mm_sqrt_round_sd, _mm_mask_sqrt_round_sd, _mm_maskz_sqrt_round_sd, _mm_mask_sqrt_sd, _mm_maskz_sqrt_sd. Vector and mask types referenced: __m128d, __mmask8.

## Control flow
Control flow is deliberately minimal: a wrapper function performs one or more intrinsic/builtin calls and stores the result. The real pass/fail decision happens after compilation through dg-final assembler pattern checks such as vsqrtsd\[ \\t\]+\[^\n\]*\{rn-sae\}\[^\{\n\]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#), vsqrtsd\[ \\t\]+\[^\n\]*\{rd-sae\}\[^\{\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#), vsqrtsd\[ \\t\]+\[^\n\]*\{rz-sae\}\[^\{\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#), vsqrtsd\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#), and 6 more.

## Dependencies
Direct includes: <immintrin.h>. Required compiler options: -mavx512f -O2.

## Integration points
Its main compiler-facing integration point is `<immintrin.h>`, which exposes the Intel intrinsic surface GCC must lower. It exercises backend builtin expansion for _mm_sqrt_round_sd, _mm_mask_sqrt_round_sd, _mm_maskz_sqrt_round_sd, _mm_mask_sqrt_sd, _mm_maskz_sqrt_sd. The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures. Use of `volatile` intentionally suppresses some optimizations; backend changes that alter how volatility interacts with intrinsic expansion can shift the generated code shape.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -mavx512f -O2. Assembler checks present: 10.
