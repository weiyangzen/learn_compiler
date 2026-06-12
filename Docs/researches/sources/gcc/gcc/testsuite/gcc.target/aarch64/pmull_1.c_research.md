# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/pmull_1.c

## Purpose
This file exercises AArch64 polynomial multiply lowering. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 4 assembler expectation(s) rather than reusable program output. The source defines `test_vmull_p64, test_vmull_high_p64`.

## Important APIs/data structures
Primary code-visible elements are defined functions `test_vmull_p64, test_vmull_high_p64`, explicit vector-typed values. Included headers: "arm_neon.h". No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The file primarily defines `test_vmull_p64, test_vmull_high_p64` and lets the testsuite inspect the generated compiler output for those symbols. Calls among local helpers include `test_vmull_p64, test_vmull_high_p64`. There is little or no standalone program orchestration beyond feeding the optimizer or instruction selector the intended pattern.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -march=armv8-a+crypto. Header dependencies visible in the file are "arm_neon.h".

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -march=armv8-a+crypto. Post-build verification uses 4 assembler scan(s).
