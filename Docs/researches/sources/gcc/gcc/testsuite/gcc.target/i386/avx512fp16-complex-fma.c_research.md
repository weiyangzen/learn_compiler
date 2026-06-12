# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-complex-fma.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-complex-fma.c` is a compile-only AVX512-FP16 intrinsic/codegen test that wraps one or more half-precision APIs and uses assembler scans to pin down the exact instruction form GCC should emit.

## Important APIs/data structures
Defined functions: avx512f_test. Intrinsics/builtins under test: _mm512_add_ph, _mm512_fmadd_pch, _mm512_setzero_ph, _mm512_fcmadd_pch, _mm512_fmul_pch, _mm512_fcmul_pch. Vector and mask types referenced: __m512h.

## Control flow
Control flow is deliberately minimal: a wrapper function performs one or more intrinsic/builtin calls and stores the result. The real pass/fail decision happens after compilation through dg-final assembler pattern checks such as vfmaddcph\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\[^\n\r]*%zmm\[0-9\]+\[^\n\r]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#), vaddph\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\[^\n\r]*%zmm\[0-9\]+\[^\n\r]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#), vfmulcph\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\[^\n\r]*%zmm\[0-9\]+\[^\n\r]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#), vfcmaddcph\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\[^\n\r]*%zmm\[0-9\]+\[^\n\r]*%zmm\[0-9\]+(?:\n|\[ \\t\]+#), and 4 more.

## Dependencies
Direct includes: <immintrin.h>. Required compiler options: -mavx512fp16 -O2 -fno-fuse-ops-with-volatile-access -Ofast.

## Integration points
Its main compiler-facing integration point is `<immintrin.h>`, which exposes the Intel intrinsic surface GCC must lower. It exercises backend builtin expansion for _mm512_add_ph, _mm512_fmadd_pch, _mm512_setzero_ph, _mm512_fcmadd_pch, _mm512_fmul_pch, and 1 more. The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures. Use of `volatile` intentionally suppresses some optimizations; backend changes that alter how volatility interacts with intrinsic expansion can shift the generated code shape.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -mavx512fp16 -O2 -fno-fuse-ops-with-volatile-access -Ofast. Assembler checks present: 8.
