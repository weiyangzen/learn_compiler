# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/nonlocal_goto_1.c

## Purpose
control-flow correctness test for nested functions and nonlocal goto across SME state transitions.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `svcr`, `__arm_streaming_compatible`.
- Attribute surface: `__arm_streaming_compatible`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `foo`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `mrs`, `str`, `ldr`, `tbz`, `smstop`, `bl`, `smstart`, `ret`.
- Nested functions and a nonlocal `goto` create the interesting control-flow edge: the compiler must restore or preserve SME state across the escape path.

## Dependencies
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" } } */`, `// { dg-final { scan-assembler {\tstp\tx19, x20,} } }`, `// { dg-final { scan-assembler {\tstp\tx21, x22,} } }`, `// { dg-final { scan-assembler {\tstp\tx23, x24,} } }`, and additional scan rules.
- External call surface: `run`.
- Backend/runtime hooks under test: `run`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `/* { dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2" } */`.
- Assembly checks: 10 DejaGNU scan or body-check directive(s) validate the generated output.
