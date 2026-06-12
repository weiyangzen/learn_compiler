# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx10_2-movrs-1.c

## Purpose
- This file is an AVX10 `compile target ! ia32` regression centered on `avx10 2-movrs-1`.
- It drives GCC through intrinsic calls, vector operators, or builtins and then constrains the expected assembly so target-specific lowering regressions are caught quickly.

## Important APIs/data structures
- Named functions: avx10_movrs_test.
- Intrinsics/builtins referenced: _mm512_loadrs_epi8, _mm512_mask_loadrs_epi8, _mm512_maskz_loadrs_epi8, _mm512_loadrs_epi32, _mm512_mask_loadrs_epi32, _mm512_maskz_loadrs_epi32, _mm512_loadrs_epi64, _mm512_mask_loadrs_epi64, _mm512_maskz_loadrs_epi64, _mm512_loadrs_epi16.
- Assembler mnemonics explicitly checked: vmovrsb, vmovrsd, vmovrsq, vmovrsw.

## Control flow
- Primary execution lives in avx10_movrs_test, with the testsuite harness entering those functions according to the file’s `dg-do` mode.
- After compilation, `dg-final` directives inspect the emitted assembly to ensure the expected mnemonic or count survives optimization.

## Dependencies
- Compilation options: "-march=x86-64-v3 -mavx10.2 -mmovrs -O2".
- Direct includes: immintrin.h.
- The AVX10 cases depend on modern `<immintrin.h>` / `<x86intrin.h>` definitions and on the backend recognizing AVX10.1 or AVX10.2 instruction forms.

## Integration points
- The file plugs directly into DejaGnu’s x86 target suite, where `dg-do`, target requirements, and final scan directives determine whether the case runs, compiles, or only inspects assembly.

## Risks
- Assembler-string checks are brittle: harmless scheduling, syntax, or register-allocation changes can fail the test even when semantics remain correct.
- The cases rely on `volatile` objects to pin codegen, so optimizer changes around volatile handling can alter instruction counts or operand shapes.

## Test/build signals
- File variant: 128-bit or scalar-width, numbered regression variant.
- Testsuite mode: compile target ! ia32.
- Assembly checks cover: vmovrsb, vmovrsd, vmovrsq, vmovrsw.
