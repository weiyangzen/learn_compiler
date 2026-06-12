# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512fp16-vcondmn-loop-1.c

## Purpose
Vectorizer coverage for conditional move loops involving `_Float16`, signed 16-bit, and unsigned 16-bit arrays. The compile half checks compare/mask instruction selection; the runtime half cross-checks vectorized loops against scalar reference loops.

## Important APIs/Data Structures
Defined or emphasized types include `u16`, `s16`. Key macros shaping the test are `CONDMOV_LOOP(size,`.

## Control Flow
This file is entirely macro-expanded loop bodies. Each generated function walks a fixed number of elements and conditionally copies `c[i]` into `d[i]` when the chosen comparison succeeds, giving the vectorizer a clean conditional-move pattern to lower.

## Dependencies
The file is mostly self-contained aside from GCC testsuite directives and the target intrinsic headers implied by its source constructs.

## Integration Points
The test is integrated into the GCC testsuite through `dg-do`, `dg-options`, and `dg-final` directives, so its primary consumer is DejaGnu rather than production code.

## Risks
Assembler regexes are sensitive to backend spelling, instruction aliases, and optimization reshaping. Legitimate codegen refactors can break the test even when semantics remain correct.

## Test/Build Signals
Directive summary: `/* { dg-do compile } */` `/* { dg-options "-O2 -mavx512fp16 -mavx512vl -mprefer-vector-width=512" } */` `/* { dg-final { scan-assembler-times "vcmpph" 27 } } */` `/* { dg-final { scan-assembler-times "(?:vpcmpw|vpcmpeqw)" 12 } } */` `/* { dg-final { scan-assembler-times "vpcmpuw" 6 } } */` Primary build/test signals come from `/* { dg-final { scan-assembler-times "vcmpph" 27 } } */`; `/* { dg-final { scan-assembler-times "(?:vpcmpw|vpcmpeqw)" 12 } } */`; `/* { dg-final { scan-assembler-times "vpcmpuw" 6 } } */`. A passing compile/assemble means both successful code generation and satisfaction of the assembler or dump-file regex checks.
