# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-conjugation-1.c

## Purpose
Compile-only opcode selection test around _mm512_conj_pch, _mm512_mask_conj_pch, _mm512_maskz_conj_pch. It gives GCC a narrow intrinsic or expression pattern and then inspects the generated assembly to ensure the AVX512-FP16 backend emits the intended instruction forms, masks, and rounding decorations.

## Important APIs/Data Structures
Primary x86 APIs are `_mm512_conj_pch`, `_mm512_mask_conj_pch`, `_mm512_maskz_conj_pch`. Entry points and helpers are `__attribute__`.

## Control Flow
Control flow is intentionally trivial. The functions are mostly straight-line wrappers that call one intrinsic variant each so assembler scanning can attribute the emitted instruction form to a single source construct without optimization noise.

## Dependencies
Direct headers: `<immintrin.h>`. It depends on x86 intrinsic declarations for AVX512-FP16 vector and mask types.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code. At the compiler boundary, the source integrates frontend intrinsic declarations with backend pattern matching: changing builtin signatures, mask conventions, or opcode selection rules would change this test’s outcome.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct. Masked forms are prone to false positives if merge-vs-zero semantics or inactive-lane preservation are misunderstood; those distinctions are exactly what these tests are guarding.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-O2 -mavx512fp16" } */` `/* { dg-final { scan-assembler-times "vpxord\[^\n\]*%zmm\[0-9\]+" 3 } } */` `/* { dg-final { scan-assembler-times "kmovw\[^\n\]*%k\[1-9\]+" 2 } } */` `/* { dg-final { scan-assembler-times "vmovaps\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)" 1 } } */` `/* { dg-final { scan-assembler-times "vmovaps\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#)" 1 } } */` Primary build/test signals come from `/* { dg-final { scan-assembler-times "vpxord\[^\n\]*%zmm\[0-9\]+" 3 } } */`; `/* { dg-final { scan-assembler-times "kmovw\[^\n\]*%k\[1-9\]+" 2 } } */`; `/* { dg-final { scan-assembler-times "vmovaps\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vmovaps\[ \\t\]+\[^\{\n\]*%zmm\[0-9\]+\{%k\[1-7\]\}\{z\}(?:\n|\[ \\t\]+#)" 1 } } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
