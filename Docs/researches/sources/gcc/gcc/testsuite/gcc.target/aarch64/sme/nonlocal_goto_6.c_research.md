# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/nonlocal_goto_6.c

## Purpose
control-flow correctness test for nested functions and nonlocal goto across SME state transitions.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_streaming_compatible`, `svcr`.
- Attribute surface: `__arm_streaming_compatible`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `bar.0`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `mrs`, `str`, `ldr`, `tbz`, `smstop`, `br`.
- Nested functions and a nonlocal `goto` create the interesting control-flow edge: the compiler must restore or preserve SME state across the escape path.

## Dependencies
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" } } */`, `// { dg-final { scan-assembler-not {smstart\t} } }`.
- External call surface: `run`.
- Backend/runtime hooks under test: `run`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `/* { dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2 -mbranch-protection=none" } */`.
- Assembly checks: 2 DejaGNU scan or body-check directive(s) validate the generated output.
