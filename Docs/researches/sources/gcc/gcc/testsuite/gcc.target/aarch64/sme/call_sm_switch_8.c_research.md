# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/call_sm_switch_8.c

## Purpose
code-generation and ABI test for streaming-mode switches around calls and indirect calls.

## Important APIs/Data Structures
- Key intrinsics/builtins: `vector`, `svint8_t`, `void`, `volatile`, `svint8x4_t`, `svbool_t`.
- Attribute surface: `streaming`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `test_z0`, `test_z3`, `test_p0`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `smstop`, `bl`, `str`, `smstart`, `ldr`, `stp`, `ldp`.

## Dependencies
- Includes: `arm_sve.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.
- The testcase also leans on SVE or NEON type definitions to stress interactions between SME mode switching and other vector ABIs.

## Integration Points
- DejaGNU integration: `// { dg-final { check-function-bodies "**" "" } }`.
- External call surface: `produce_z0`, `consume_z0`, `produce_z3`, `consume_z3`, `produce_p0`, `consume_p0`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls -msve-vector-bits=128" }`.
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
