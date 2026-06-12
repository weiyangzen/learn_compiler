# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/nonlocal_goto_5.c

## Purpose
control-flow correctness test for nested functions and nonlocal goto across SME state transitions.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_streaming`.
- Attribute surface: `__arm_streaming`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `bar.0`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `smstop`, `br`.
- Nested functions and a nonlocal `goto` create the interesting control-flow edge: the compiler must restore or preserve SME state across the escape path.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" } } */`, `// { dg-final { scan-assembler-not {smstart\t} } }`, `// { dg-final { scan-assembler-not {mrs\t} } }`.
- External call surface: `run`.
- Backend/runtime hooks under test: `run`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `/* { dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2 -mbranch-protection=none" } */`.
- Assembly checks: 3 DejaGNU scan or body-check directive(s) validate the generated output.
