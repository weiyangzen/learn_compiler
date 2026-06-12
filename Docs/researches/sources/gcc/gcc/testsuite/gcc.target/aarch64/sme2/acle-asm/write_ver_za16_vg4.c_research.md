# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/write_ver_za16_vg4.c

## Purpose
This file is a compile-only SME2 ACLE assembly-lowering test for vertical `za16` writes with `vg4` grouping. It verifies that the vertical `svwrite_ver_*` entry points land on the correct ZA slice and encode row/index operands in the expected `mova` sequence.

## Important APIs/Data Structures
- Direct includes: `test_sme2_acle.h`.
- Macro-generated entry points: `write_za16_s16_z0_0_0`, `write_za16_u16_z4_1_1`, `write_za16_f16_z28_0_w11`, `write_za16_s16_z0_1_w12`, `write_za16_u16_z18_0_w15`, `write_za16_bf16_z23_1_w12p4`, and 7 more.
- Key callable APIs are intrinsics `svwrite_ver_za16_s16_vg4`, `svwrite_ver_za16_u16_vg4`, `svwrite_ver_za16_f16_vg4`, `svwrite_ver_za16_bf16_vg4`.
- The expected low-level instruction vocabulary is anchored by `write`, `mov`, `mova`, `ret`, `add`, `sub`.

## Control Flow
The file is mostly straight-line wrapper code: 13 small entry point(s) each perform one intrinsic operation and return. Variation comes from operand selection and, in some cases, one-step index arithmetic such as `mov`, `add`, or `sub` before the final instruction.

## Dependencies
- Quoted includes: `test_sme2_acle.h` is a direct local include.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Final verification: inline regex body checking.
