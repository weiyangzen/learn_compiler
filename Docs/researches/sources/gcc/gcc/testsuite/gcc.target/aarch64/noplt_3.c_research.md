# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/noplt_3.c

## Purpose
This file exercises AArch64 `-fno-plt` and `noplt` call lowering. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 4 assembler expectation(s) rather than reusable program output. The source defines `cal, cal_novalue`.

## Important APIs/data structures
Primary code-visible elements are defined functions `cal, cal_novalue`. The file does not rely on explicit include directives. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The file primarily defines `cal, cal_novalue` and lets the testsuite inspect the generated compiler output for those symbols. Calls among local helpers include `cal, cal_novalue`. There is little or no standalone program orchestration beyond feeding the optimizer or instruction selector the intended pattern.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O2 -fpic -fno-plt. Effective-target gates: fpic. Skip conditions are encoded directly in the source: /* { dg-skip-if "-mcmodel=large, no support for -fpic" { aarch64-*-* } { "-mcmodel=large" } { "" } } */. The test also relies on AArch64-specific frontend, ABI, or driver behavior rather than target-independent C semantics alone.

## Integration points
The testcase integrates with the AArch64 backend, final assembler emission, ELF relocation and call-sequence lowering. Assembler regexes provide the final integration point with instruction selection, scheduling, symbol naming, or relocation emission.

## Risks
Assembler regexes may overfit instruction spelling, scheduling, or register allocation choices that are semantically interchangeable.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -O2 -fpic -fno-plt. Effective-target prerequisites: fpic. Post-build verification uses 4 assembler scan(s).
