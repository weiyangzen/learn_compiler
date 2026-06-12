# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/write_hor_za8_vg4.c

## Purpose
This file is a compile-only SME2 ACLE assembly-lowering test for horizontal `za8` writes with `vg4` grouping. It checks that the `svwrite_hor_*` variants in this source become the expected `mova` forms and that immediate, register, `add`, and `sub` row expressions are preserved in the emitted assembler.

## Important APIs/Data Structures
- Direct includes: `test_sme2_acle.h`.
- Macro-generated entry points: `write_za8_s8_z0_0_0`, `write_za8_u8_z4_0_1`, `write_za8_mf8_z4_0_1`, `write_za8_s8_z28_0_w11`, `write_za8_s8_z0_0_w12`, `write_za8_u8_z18_0_w15`, and 18 more.
- Key callable APIs are intrinsics `svwrite_hor_za8_s8_vg4`, `svwrite_hor_za8_u8_vg4`, `svwrite_hor_za8_mf8_vg4`.
- The expected low-level instruction vocabulary is anchored by `write`, `mov`, `mova`, `ret`, `add`, `sub`.

## Control Flow
The file is mostly straight-line wrapper code: 24 small entry point(s) each perform one intrinsic operation and return. Variation comes from operand selection and, in some cases, one-step index arithmetic such as `mov`, `add`, or `sub` before the final instruction.

## Dependencies
- Quoted includes: `test_sme2_acle.h` is a direct local include.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Final verification: inline regex body checking.
