# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-fma-1.c

## Purpose
Compile-only opcode selection test. It gives GCC a narrow intrinsic or expression pattern and then inspects the generated assembly to ensure the AVX512-FP16 backend emits the intended instruction forms, masks, and rounding decorations.

## Important APIs/Data Structures
Defined or emphasized types include `v32hf`. Entry points and helpers are `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`.

## Control Flow
Control flow is intentionally trivial. The functions are mostly straight-line wrappers that call one intrinsic variant each so assembler scanning can attribute the emitted instruction form to a single source construct without optimization noise.

## Dependencies
The file is mostly self-contained aside from GCC testsuite directives and the target intrinsic headers implied by its source constructs.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct. Fast-math assumptions intentionally relax IEEE semantics; if the compiler changes when those assumptions are applied, this test may expose either a real regression or a test expectation mismatch.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-Ofast -mavx512fp16" } */` `/* { dg-final { scan-assembler-times "vfmadd132sh\[^\n\r\]*xmm\[0-9\]" 1 } } */` `/* { dg-final { scan-assembler-times "vfnmadd132sh\[^\n\r\]*xmm\[0-9\]" 1 } } */` `/* { dg-final { scan-assembler-times "vfmsub132sh\[^\n\r\]*xmm\[0-9\]" 1 } } */` `/* { dg-final { scan-assembler-times "vfnmsub132sh\[^\n\r\]*xmm\[0-9\]" 1 } } */` ... Primary build/test signals come from `/* { dg-final { scan-assembler-times "vfmadd132sh\[^\n\r\]*xmm\[0-9\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfnmadd132sh\[^\n\r\]*xmm\[0-9\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmsub132sh\[^\n\r\]*xmm\[0-9\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfnmsub132sh\[^\n\r\]*xmm\[0-9\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmadd132ph\[^\n\r\]*zmm\[0-9\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfnmadd132ph\[^\n\r\]*zmm\[0-9\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmsub132ph\[^\n\r\]*zmm\[0-9\]" 1 } } */`; `/* { dg-final { scan-assembler-times "vfnmsub132ph\[^\n\r\]*zmm\[0-9\]" 1 } } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
