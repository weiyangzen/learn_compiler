# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-vcomish-1a.c

## Purpose
Compile-only opcode selection test around _mm_comi_round_sh, _mm_comi_sh, _mm_comieq_sh. It gives GCC a narrow intrinsic or expression pattern and then inspects the generated assembly to ensure the AVX512-FP16 backend emits the intended instruction forms, masks, and rounding decorations.

## Important APIs/Data Structures
Primary x86 APIs are `_mm_comi_round_sh`, `_mm_comi_sh`, `_mm_comieq_sh`, `_mm_comilt_sh`, `_mm_comile_sh`, `_mm_comigt_sh`, `_mm_comige_sh`, `_mm_comineq_sh`, `_mm_ucomieq_sh`, `_mm_ucomilt_sh`, plus related masked/rounded variants. Entry points and helpers are `avx512f_test`.

## Control Flow
Control flow is intentionally trivial. The functions are mostly straight-line wrappers that call one intrinsic variant each so assembler scanning can attribute the emitted instruction form to a single source construct without optimization noise.

## Dependencies
Direct headers: `<immintrin.h>`. It depends on x86 intrinsic declarations for AVX512-FP16 vector and mask types.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code. At the compiler boundary, the source integrates frontend intrinsic declarations with backend pattern matching: changing builtin signatures, mask conventions, or opcode selection rules would change this test’s outcome.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-mavx512fp16 -O2" } */` `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$3\[^\n\r]*\{sae\}\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */` `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$7\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */` `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$16\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */` `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$1\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */` ... Primary build/test signals come from `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$3\[^\n\r]*\{sae\}\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$7\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$16\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$1\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$2\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$14\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$13\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vcmpsh\[ \\t\]+\\\$20\[^\n\r0-9]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%k\[0-9\]\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; additional scan directives cover the remaining variants. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
