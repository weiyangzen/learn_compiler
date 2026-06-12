# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/narrow_high-intrinsics.c

## Purpose
This file exercises AArch64 high-half narrowing and combine lowering. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 32 assembler expectation(s) rather than reusable program output.

## Important APIs/data structures
Primary code-visible elements are explicit vector-typed values. Included headers: "arm_neon.h". No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body. Named macros introduced locally: TWO, TWOn, ONE.

## Control flow
There is minimal explicit control flow in the source; the testcase exists mostly as a static input for option parsing, declaration checking, or final-code inspection.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O3. Header dependencies visible in the file are "arm_neon.h".

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -O3. Post-build verification uses 32 assembler scan(s).
