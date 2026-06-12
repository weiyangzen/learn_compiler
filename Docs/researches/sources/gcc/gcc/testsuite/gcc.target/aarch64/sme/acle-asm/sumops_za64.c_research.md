# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/sumops_za64.c

## Purpose
macro-driven ACLE assembly test for SME outer-product accumulation intrinsics, checking signed or unsigned opcode selection and ZA tile targeting.

## Important APIs/Data Structures
- Macro surface: `TEST_DUAL_ZA`.
- Key intrinsics/builtins: `svint16_t`, `svuint16_t`, `svsumops_za64_s16_m`, `svsumops_za64_m`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `sumops_za64_s16_0_p0_p1_z0_z4`, `sumops_za64_s16_0_p1_p0_z4_z0`, `sumops_za64_s16_7_p0_p1_z0_z4`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `sumops`, `ret`.

## Dependencies
- Includes: `test_sme_acle.h`.
- Target toggles: `#pragma GCC target "+sme-i16i64"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
