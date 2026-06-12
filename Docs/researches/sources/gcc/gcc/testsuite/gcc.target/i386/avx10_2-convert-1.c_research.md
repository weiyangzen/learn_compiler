# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-convert-1.c

## Purpose
- This file is an AVX10 `compile` regression centered on `avx10 2-convert-1`.
- It drives GCC through intrinsic calls, vector operators, or builtins and then constrains the expected assembly so target-specific lowering regressions are caught quickly.

## Important APIs/data structures
- Named functions: avx10_2_test, avx10_2_vcvtbiasph2bf8_test, avx10_2_vcvtbiasph2bf8s_test, avx10_2_vcvtbiasph2hf8_test, avx10_2_vcvtbiasph2hf8s_test, avx10_2_vcvt2ph2bf8_test, avx10_2_vcvt2ph2bf8s_test, avx10_2_vcvt2ph2hf8_test.
- Intrinsics/builtins referenced: _mm_cvtx2ps_ph, _mm_mask_cvtx2ps_ph, _mm_maskz_cvtx2ps_ph, _mm256_cvtx2ps_ph, _mm256_mask_cvtx2ps_ph, _mm256_maskz_cvtx2ps_ph, _mm512_cvtx2ps_ph, _mm512_mask_cvtx2ps_ph, _mm512_maskz_cvtx2ps_ph, _mm512_cvtx_round2ps_ph.
- Assembler mnemonics explicitly checked: vcvt2ps2phx, vcvtbiasph2bf8, vcvtbiasph2bf8s, vcvtbiasph2hf8, vcvtbiasph2hf8s, vcvt2ph2bf8, vcvt2ph2bf8s, vcvt2ph2hf8, vcvt2ph2hf8s, vcvthf82ph.

## Control flow
- Primary execution lives in avx10_2_test, avx10_2_vcvtbiasph2bf8_test, avx10_2_vcvtbiasph2bf8s_test, avx10_2_vcvtbiasph2hf8_test, with the testsuite harness entering those functions according to the file’s `dg-do` mode.
- After compilation, `dg-final` directives inspect the emitted assembly to ensure the expected mnemonic or count survives optimization.

## Dependencies
- Compilation options: "-march=x86-64-v3 -mavx10.2 -O2 -fno-fuse-ops-with-volatile-access".
- Direct includes: immintrin.h.
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- The file plugs directly into DejaGnu’s x86 target suite, where `dg-do`, target requirements, and final scan directives determine whether the case runs, compiles, or only inspects assembly.

## Risks
- Assembler-string checks are brittle: harmless scheduling, syntax, or register-allocation changes can fail the test even when semantics remain correct.
- The cases rely on `volatile` objects to pin codegen, so optimizer changes around volatile handling can alter instruction counts or operand shapes.

## Test/build signals
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: compile.
- Assembly checks cover: vcvt2ps2phx, vcvtbiasph2bf8, vcvtbiasph2bf8s, vcvtbiasph2hf8, vcvtbiasph2hf8s, vcvt2ph2bf8, vcvt2ph2bf8s, vcvt2ph2hf8, vcvt2ph2hf8s, vcvthf82ph, vcvtph2bf8x, vcvtph2bf8y.
