# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/nonlocal_goto_7.c

## Purpose
control-flow correctness test for nested functions and nonlocal goto across SME state transitions.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_inout`.
- Attribute surface: `__arm_inout("za")`.

## Control Flow
- The code is intentionally straight-line so the compiler pass under test, rather than C-level branching, dominates the observed behaviour.
- Nested functions and a nonlocal `goto` create the interesting control-flow edge: the compiler must restore or preserve SME state across the escape path.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- DejaGNU integration: `// { dg-final { scan-assembler-not {\tsmstart\t} } }`, `// { dg-final { scan-assembler-not {\tsmstop\t} } }`.
- External call surface: `run`, `callee`.
- Backend/runtime hooks under test: `run`, `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Compiler options: `/* { dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2" } */`.
- Assembly checks: 2 DejaGNU scan or body-check directive(s) validate the generated output.
