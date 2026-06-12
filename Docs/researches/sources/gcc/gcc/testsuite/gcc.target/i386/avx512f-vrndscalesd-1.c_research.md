# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vrndscalesd-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vrndscalesd-1.c` is a compile-only AVX-512 intrinsic test. It calls _mm_roundscale_sd, _mm_roundscale_round_sd, _mm_mask_roundscale_sd, and 3 more and relies on final assembler scans to prove GCC selected the intended EVEX instruction encoding.

## Important APIs/data structures
Defined functions: avx512f_test. Intrinsics/builtins under test: _mm_roundscale_sd, _mm_roundscale_round_sd, _mm_mask_roundscale_sd, _mm_mask_roundscale_round_sd, _mm_maskz_roundscale_sd, _mm_maskz_roundscale_round_sd. Vector and mask types referenced: __m128d, __mmask8.

## Control flow
Control flow is deliberately minimal: a wrapper function performs one or more intrinsic/builtin calls and stores the result. The real pass/fail decision happens after compilation through dg-final assembler pattern checks such as vrndscalesd\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#), vrndscalesd\[ \\t\]+\[^\n\]*\{sae\}\[^\{\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#), vrndscalesd\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#), vrndscalesd\[ \\t\]+\[^\n\]*\{sae\}\[^\{\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\[^\n\]*%xmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#), and 8 more.

## Dependencies
Direct includes: <immintrin.h>. Required compiler options: -mavx512f -O2.

## Integration points
Its main compiler-facing integration point is `<immintrin.h>`, which exposes the Intel intrinsic surface GCC must lower. It exercises backend builtin expansion for _mm_roundscale_sd, _mm_roundscale_round_sd, _mm_mask_roundscale_sd, _mm_mask_roundscale_round_sd, _mm_maskz_roundscale_sd, and 1 more. The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures. Use of `volatile` intentionally suppresses some optimizations; backend changes that alter how volatility interacts with intrinsic expansion can shift the generated code shape.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -mavx512f -O2. Assembler checks present: 12.
