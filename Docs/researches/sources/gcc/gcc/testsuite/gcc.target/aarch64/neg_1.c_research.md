# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/neg_1.c

## Purpose
This file exercises AArch64 arithmetic negation and carry/borrow instruction selection. It is a run-mode GCC testsuite case for AArch64 whose observable result is checked through 4 assembler expectation(s) rather than reusable program output. The source defines `neg64, neg64_in_dreg, neg32, neg32_in_sreg, main`.

## Important APIs/data structures
Primary code-visible elements are defined functions `neg64, neg64_in_dreg, neg32, neg32_in_sreg, main`. The file does not rely on explicit include directives. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The testcase executes through `neg64, neg64_in_dreg, neg32, neg32_in_sreg, main` with 4 branch point(s), explicit runtime validation. Runtime-oriented cases in this directory usually validate results in `main` and then rely on the process exit status, with any `dg-final` scans acting as secondary build-time confirmation.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O2 -fno-inline --save-temps.

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `run`. Compile/driver options: -O2 -fno-inline --save-temps. Post-build verification uses 4 assembler scan(s).
