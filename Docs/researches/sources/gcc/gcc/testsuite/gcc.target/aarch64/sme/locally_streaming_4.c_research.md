# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/locally_streaming_4.c

## Purpose
code-generation test for locally streaming entry/exit sequences and value marshalling.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_locally_streaming`, `vl`, `svint8x4_t`, `svbool_t`.
- Attribute surface: `__arm_locally_streaming`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `test_d0`, `test_d7`, `test_q7`, `test_z7`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `smstart`, `fmov`, `smstop`, `stp`, `ldp`, `addvl`, `str`, `ldr`.

## Dependencies
- Includes: `arm_neon.h`, `arm_sve.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.
- The testcase also leans on SVE or NEON type definitions to stress interactions between SME mode switching and other vector ABIs.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" } } */`.
- External call surface: `consume_d0`, `consume_d7`, `consume_q7`, `consume_z7`, `consume_p3`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer" }`.
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
