# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vshufpd-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vshufpd-1.c` is a compile-only AVX-512 intrinsic test. It calls _mm512_shuffle_pd, _mm512_mask_shuffle_pd, _mm512_maskz_shuffle_pd and relies on final assembler scans to prove GCC selected the intended EVEX instruction encoding.

## Important APIs/data structures
Defined functions: avx512f_test. Intrinsics/builtins under test: _mm512_shuffle_pd, _mm512_mask_shuffle_pd, _mm512_maskz_shuffle_pd. Vector and mask types referenced: __m512d.

## Control flow
Control flow is deliberately minimal: a wrapper function performs one or more intrinsic/builtin calls and stores the result. The real pass/fail decision happens after compilation through dg-final assembler pattern checks such as vshufpd\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#), vshufpd\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#), vshufpd\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#), vshufpd\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#), and 2 more.

## Dependencies
Direct includes: <immintrin.h>. Required compiler options: -O2 -mavx512f.

## Integration points
Its main compiler-facing integration point is `<immintrin.h>`, which exposes the Intel intrinsic surface GCC must lower. It exercises backend builtin expansion for _mm512_shuffle_pd, _mm512_mask_shuffle_pd, _mm512_maskz_shuffle_pd. The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -O2 -mavx512f. Assembler checks present: 6.
