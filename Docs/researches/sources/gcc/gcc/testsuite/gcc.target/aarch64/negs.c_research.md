# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/negs.c

## Purpose
This file exercises AArch64 `negs` instruction selection with and without shifts. It is a run-mode GCC testsuite case for AArch64 whose observable result is checked through 4 assembler expectation(s) rather than reusable program output. The source defines `negs_si_test1, negs_si_test3, negs_di_test1, negs_di_test3, main`.

## Important APIs/data structures
Primary code-visible elements are defined functions `negs_si_test1, negs_si_test3, negs_di_test1, negs_di_test3, main`, typedefs `s64`. The file does not rely on explicit include directives. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The testcase executes through `negs_si_test1, negs_si_test3, negs_di_test1, negs_di_test3, main` with 12 branch point(s), explicit runtime validation. Runtime-oriented cases in this directory usually validate results in `main` and then rely on the process exit status, with any `dg-final` scans acting as secondary build-time confirmation.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O2 --save-temps.

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `run`. Compile/driver options: -O2 --save-temps. Post-build verification uses 4 assembler scan(s).
