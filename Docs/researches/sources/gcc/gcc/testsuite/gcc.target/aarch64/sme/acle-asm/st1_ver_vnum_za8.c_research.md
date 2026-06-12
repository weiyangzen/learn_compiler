# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/st1_ver_vnum_za8.c

## Purpose
macro-driven ACLE assembly test that checks `svst1_*_za*` builtins map onto the expected ZA tile store instructions and address calculations.

## Important APIs/Data Structures
- Macro surface: `TEST_STORE_ZA`.
- Key intrinsics/builtins: `svst1_ver_vnum_za8`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `st1_vnum_za8_0_0_1`, `st1_vnum_za8_0_1_1`, `st1_vnum_za8_0_0_16`, `st1_vnum_za8_0_1_16`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `incb`, `st1b`, `b`, `ret`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
