# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-vector-complex-float.c

## Purpose
Vectorizer/codegen test for `_Complex _Float16` multiply and fused multiply-add patterns. It checks that GCC recognizes complex multiply forms and emits the dedicated AVX512-FP16 complex instructions instead of decomposing them into ordinary half operations.

## Important APIs/Data Structures
Key macros shaping the test are `TYPE`, `N`. Entry points and helpers are `fma0`, `fmaconj`, `fmul`, `fmulconj`.

## Control Flow
Each function is a counted loop over `N` complex `_Float16` values. The only branching is the loop back-edge; the interesting control flow is whether GCC recognizes the multiply/add-conjugate idioms as vectorizable complex operations.

## Dependencies
Direct headers: `#include<complex.h>`.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct. Fast-math assumptions intentionally relax IEEE semantics; if the compiler changes when those assumptions are applied, this test may expose either a real regression or a test expectation mismatch.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-O2 -ffast-math -mavx512fp16 -mavx512vl -mprefer-vector-width=512" } */` `/* { dg-final { scan-assembler-times "vfmaddcph\[ \\t\]" 1 } } */` `/* { dg-final { scan-assembler-not "vfmadd\[123]*ph\[ \\t\]"} } */` `/* { dg-final { scan-assembler-not "vfmadd\[123]*sh\[ \\t\]"} } */` `/* { dg-final { scan-assembler-times "vfcmaddcph\[ \\t\]" 1 } } */` ... Primary build/test signals come from `/* { dg-final { scan-assembler-times "vfmaddcph\[ \\t\]" 1 } } */`; `/* { dg-final { scan-assembler-not "vfmadd\[123]*ph\[ \\t\]"} } */`; `/* { dg-final { scan-assembler-not "vfmadd\[123]*sh\[ \\t\]"} } */`; `/* { dg-final { scan-assembler-times "vfcmaddcph\[ \\t\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmulcph\[ \\t\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfcmulcph\[ \\t\]" 1 } } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
