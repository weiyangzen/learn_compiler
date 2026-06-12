# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/nofp_2.c

## Purpose
This file exercises AArch64 no-FP mode handling and diagnostic coverage. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 2 diagnostic annotation(s) rather than reusable program output. The source defines `test, ok`.

## Important APIs/data structures
Primary code-visible elements are defined functions `test, ok`. The file does not rely on explicit include directives. No unusual source attributes are present beyond ordinary C declarations. There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
The file primarily defines `test, ok` and lets the testsuite inspect the generated compiler output for those symbols. Calls among local helpers include `test, ok`. There is little or no standalone program orchestration beyond feeding the optimizer or instruction selector the intended pattern.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair.

## Integration points
The testcase integrates with the AArch64 backend.

## Risks
The main risk is silent backend drift: a previously fixed AArch64 bug could reappear unless this narrow source pattern keeps being compiled in CI.

## Test/build signals
DejaGnu mode: `compile`. Expected diagnostics are embedded inline: register int q0 asm ("q0"); // { dg-error "not general enough" }, register int q1 asm ("q1"); // { dg-error "not general enough" }. There are no `dg-final` scan directives; success is determined by compilation or execution outcome.
