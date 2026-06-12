# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-neg-1a.c

## Purpose
Compile-only opcode selection test. It gives GCC a narrow intrinsic or expression pattern and then inspects the generated assembly to ensure the AVX512-FP16 backend emits the intended instruction forms, masks, and rounding decorations.

## Important APIs/Data Structures
Entry points and helpers are `neghf`, `neghf512`.

## Control Flow
Control flow is intentionally trivial. The functions are mostly straight-line wrappers that call one intrinsic variant each so assembler scanning can attribute the emitted instruction form to a single source construct without optimization noise.

## Dependencies
Direct headers: `#include<immintrin.h>`. It depends on x86 intrinsic declarations for AVX512-FP16 vector and mask types.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-O2 -mavx512fp16" } */` `/* { dg-final { scan-assembler-times "vpxord\[ \\t\]+\[^\n\r\]*%zmm0" 1 } } */` `/* { dg-final { scan-assembler-times "vxorps\[ \\t\]+\[^\n\r\]*%xmm0" 1 } } */` Primary build/test signals come from `/* { dg-final { scan-assembler-times "vpxord\[ \\t\]+\[^\n\r\]*%zmm0" 1 } } */`; `/* { dg-final { scan-assembler-times "vxorps\[ \\t\]+\[^\n\r\]*%xmm0" 1 } } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
