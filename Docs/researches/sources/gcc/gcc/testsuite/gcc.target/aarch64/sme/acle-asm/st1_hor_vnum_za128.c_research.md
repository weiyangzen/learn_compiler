# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/st1_hor_vnum_za128.c

## Purpose
macro-driven ACLE assembly test that checks `svst1_*_za*` builtins map onto the expected ZA tile store instructions and address calculations.

## Important APIs/Data Structures
- Macro surface: `TEST_STORE_ZA`.
- Key intrinsics/builtins: `svst1_hor_vnum_za128`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `st1_vnum_za128_0_0_0`, `st1_vnum_za128_7_1_0`, `st1_vnum_za128_11_1_5`, `st1_vnum_za128_3_w0_0`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `ret`, `incb`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
