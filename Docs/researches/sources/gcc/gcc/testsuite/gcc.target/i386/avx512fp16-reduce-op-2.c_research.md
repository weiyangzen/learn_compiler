# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-reduce-op-2.c

## Purpose
Compile-only opcode selection test. It gives GCC a narrow intrinsic or expression pattern and then inspects the generated assembly to ensure the AVX512-FP16 backend emits the intended instruction forms, masks, and rounding decorations.

## Important APIs/Data Structures
Entry points and helpers are `__attribute__`.

## Control Flow
Control flow is intentionally trivial. The functions are mostly straight-line wrappers that call one intrinsic variant each so assembler scanning can attribute the emitted instruction form to a single source construct without optimization noise.

## Dependencies
The file is mostly self-contained aside from GCC testsuite directives and the target intrinsic headers implied by its source constructs.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code.

## Risks
Fast-math assumptions intentionally relax IEEE semantics; if the compiler changes when those assumptions are applied, this test may expose either a real regression or a test expectation mismatch.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-O2 -msse2 -mprefer-vector-width=512 -fdump-tree-optimized" } */` `/* { dg-final { scan-tree-dump-times "\.REDUC_PLUS" 3 "optimized" } } */` `/* { dg-final { scan-tree-dump-times "\.REDUC_MIN" 3 "optimized" } } */` `/* { dg-final { scan-tree-dump-times "\.REDUC_MAX" 3 "optimized" } } */` Primary build/test signals come from `/* { dg-options "-O2 -msse2 -mprefer-vector-width=512 -fdump-tree-optimized" } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks. The optimized dump is part of the observable contract, so tree-pass output shape matters alongside final assembly.
