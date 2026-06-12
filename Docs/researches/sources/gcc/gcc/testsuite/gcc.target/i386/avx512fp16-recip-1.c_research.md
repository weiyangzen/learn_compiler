# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-recip-1.c

## Purpose
Reciprocal/reciprocal-square-root optimization test for `_Float16`. The compile case checks fast-math pattern selection, while the runtime companion confirms optimized and non-optimized paths still agree closely enough.

## Important APIs/Data Structures
Compiler builtins used include `__builtin_sqrtf16`. Key macros shaping the test are `FAST_ATTR`. Entry points and helpers are `__attribute__`, `scalar_hf_rsqrt_fast`, `vector_hf_rcp_fast`, `vector_hf_rsqrt_fast`.

## Control Flow
Each function is a compact arithmetic kernel: either a scalar division, scalar reciprocal-square-root form, or a simple counted loop over arrays. The simplicity makes it easy for the optimizer to replace divide/sqrt sequences with reciprocal estimate plus multiply refinements.

## Dependencies
The file is mostly self-contained aside from GCC testsuite directives and the target intrinsic headers implied by its source constructs.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct. Fast-math assumptions intentionally relax IEEE semantics; if the compiler changes when those assumptions are applied, this test may expose either a real regression or a test expectation mismatch.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-O3 -mavx512fp16 -mavx512vl -ffast-math" } */` `/* { dg-final { scan-assembler "vrcpsh.*\n.*vmulsh" } } */` `/* { dg-final { scan-assembler "vrcpph.*\n.*vmulph" } } */` `/* { dg-final { scan-assembler "vrsqrtsh.*\n.*vmulsh" } } */` `/* { dg-final { scan-assembler "vrsqrtph.*\n.*vmulph" } } */` ... Primary build/test signals come from `/* { dg-final { scan-assembler "vrcpsh.*\n.*vmulsh" } } */`; `/* { dg-final { scan-assembler "vrcpph.*\n.*vmulph" } } */`; `/* { dg-final { scan-assembler "vrsqrtsh.*\n.*vmulsh" } } */`; `/* { dg-final { scan-assembler "vrsqrtph.*\n.*vmulph" } } */`; `/* { dg-final { scan-assembler-not "vsqrtsh" } } */`; `/* { dg-final { scan-assembler-not "vsqrtph" } } */`; `/* { dg-final { scan-assembler-not "vdivsh" } } */`; `/* { dg-final { scan-assembler-not "vdivph" } } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
