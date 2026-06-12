# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/read_ver_za8.c

## Purpose
macro-driven ACLE assembly test that verifies vertical ZA read intrinsics lower to the expected `mova` forms across immediate, register, tied, and untied cases.

## Important APIs/Data Structures
- Macro surface: `TEST_READ_ZA`.
- Key intrinsics/builtins: `svint8_t`, `svread_ver_za8_s8_m`, `svread_ver_za8_m`, `svuint8_t`, `svread_ver_za8_u8_m`, `svmfloat8_t`, `svread_ver_za8_mf8_m`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `read_za8_s8_0_0_tied`, `read_za8_s8_0_1_tied`, `read_za8_s8_0_w0_tied`, `read_za8_s8_0_w0p1_tied`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `mova`, `b`, `ret`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
