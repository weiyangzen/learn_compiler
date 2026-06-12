# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/no-inline-lrint_3.c

## Purpose
This file exercises AArch64 `lrint` lowering without unwanted inline expansion. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 4 assembler expectation(s) rather than reusable program output.

## Important APIs/data structures
Primary code-visible elements are small scalar-only helpers. The file does not rely on explicit include directives. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body. Named macros introduced locally: TEST.

## Control flow
There is minimal explicit control flow in the source; the testcase exists mostly as a static input for option parsing, declaration checking, or final-code inspection.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O3 -fno-math-errno -fno-fp-int-builtin-inexact. Effective-target gates: ilp32.

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -O3 -fno-math-errno -fno-fp-int-builtin-inexact. Effective-target prerequisites: ilp32. Post-build verification uses 4 assembler scan(s).
