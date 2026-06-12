# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/usmopa_za32.c

## Purpose
macro-driven ACLE assembly test for SME outer-product accumulation intrinsics, checking signed or unsigned opcode selection and ZA tile targeting.

## Important APIs/Data Structures
- Macro surface: `TEST_DUAL_ZA`.
- Key intrinsics/builtins: `svuint8_t`, `svint8_t`, `svusmopa_za32_u8_m`, `svusmopa_za32_m`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `usmopa_za32_u8_0_p0_p1_z0_z4`, `usmopa_za32_u8_0_p1_p0_z4_z0`, `usmopa_za32_u8_3_p0_p1_z0_z4`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `usmopa`, `b`, `ret`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
