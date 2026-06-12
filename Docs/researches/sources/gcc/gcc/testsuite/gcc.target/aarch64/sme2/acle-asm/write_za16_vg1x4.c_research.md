# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/write_za16_vg1x4.c

## Purpose
This file tests the generic SME2 ZA write intrinsics for `za16` with `vg1x4` grouping. The goal is to prove that tuple writes lower directly to the right ZA tile write instruction shape rather than being expanded into less specific register shuffles.

## Important APIs/Data Structures
- Direct includes: `test_sme2_acle.h`.
- Macro-generated entry points: `write_0_z0`, `write_w0_z0`, `write_w7_z0`, `write_w8_z0`, `write_w11_z0`, `write_w12_z0`, and 7 more.
- Key callable APIs are intrinsics `svwrite_za16_s16_vg1x4`, `svwrite_za16_vg1x4`, `svwrite_za16_u16_vg1x4`, `svwrite_za16_f16_vg1x4`, `svwrite_za16_bf16_vg1x4`.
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
