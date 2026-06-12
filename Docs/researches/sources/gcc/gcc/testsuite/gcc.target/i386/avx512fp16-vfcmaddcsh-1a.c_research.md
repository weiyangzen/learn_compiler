# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-vfcmaddcsh-1a.c

## Purpose
Compile-only opcode selection test around _mm_fcmadd_sch, _mm_mask_fcmadd_sch, _mm_mask3_fcmadd_sch. It gives GCC a narrow intrinsic or expression pattern and then inspects the generated assembly to ensure the AVX512-FP16 backend emits the intended instruction forms, masks, and rounding decorations.

## Important APIs/Data Structures
Primary x86 APIs are `_mm_fcmadd_sch`, `_mm_mask_fcmadd_sch`, `_mm_mask3_fcmadd_sch`, `_mm_maskz_fcmadd_sch`, `_mm_fcmadd_round_sch`, `_mm_mask_fcmadd_round_sch`, `_mm_mask3_fcmadd_round_sch`, `_mm_maskz_fcmadd_round_sch`. Entry points and helpers are `avx128f_test`.

## Control Flow
Control flow is intentionally trivial. The functions are mostly straight-line wrappers that call one intrinsic variant each so assembler scanning can attribute the emitted instruction form to a single source construct without optimization noise.

## Dependencies
Direct headers: `<immintrin.h>`. It depends on x86 intrinsic declarations for AVX512-FP16 vector and mask types.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code. At the compiler boundary, the source integrates frontend intrinsic declarations with backend pattern matching: changing builtin signatures, mask conventions, or opcode selection rules would change this test’s outcome.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct. Masked forms are prone to false positives if merge-vs-zero semantics or inactive-lane preservation are misunderstood; those distinctions are exactly what these tests are guarding.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-mavx512fp16 -O2" } */` `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 1 } } */` `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\{%k\[0-9\]\}\[^\{\n\r]*(?:\n|\[ \\t\]+#)" 2 } } */` `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\{%k\[0-9\]\}\{z\}\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */` `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\{rn-sae\}\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 1 } } */` ... Primary build/test signals come from `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\{%k\[0-9\]\}\[^\{\n\r]*(?:\n|\[ \\t\]+#)" 2 } } */`; `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\{%k\[0-9\]\}\{z\}\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\{rn-sae\}\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\{rn-sae\}\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\{%k\[0-9\]\}\[^\n\r]*(?:\n|\[ \\t\]+#)" 2 } } */`; `/* { dg-final { scan-assembler-times "vfcmaddcsh\[ \\t\]+\{rz-sae\}\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\{%k\[0-9\]\}\{z\}\[^\n\r]*(?:\n|\[ \\t\]+#)" 1 } } */`; `/* { dg-final { scan-assembler-times "vmovss\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)" 2 } } */`; `/* { dg-final { scan-assembler-times "vmovss\[ \\t\]+\[^\{\n\]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\[^\n\r]*%xmm\[0-9\]+\{%k\[0-9\]\}+(?:\n|\[ \\t\]+#)" 2 } } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
