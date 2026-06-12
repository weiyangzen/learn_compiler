# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/no_merge_trunc_signed_zero.c

## Purpose
This file exercises AArch64 truncation merging in the presence of signed-zero constraints. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 6 assembler expectation(s) rather than reusable program output. The source defines `f1, f2`.

## Important APIs/data structures
Primary code-visible elements are defined functions `f1, f2`. Included headers: <math.h>. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The file primarily defines `f1, f2` and lets the testsuite inspect the generated compiler output for those symbols. Calls among local helpers include `f1, f2`. There is little or no standalone program orchestration beyond feeding the optimizer or instruction selector the intended pattern.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O2 -fno-trapping-math -fsigned-zeros. Header dependencies visible in the file are <math.h>.

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -O2 -fno-trapping-math -fsigned-zeros. Post-build verification uses 6 assembler scan(s).
