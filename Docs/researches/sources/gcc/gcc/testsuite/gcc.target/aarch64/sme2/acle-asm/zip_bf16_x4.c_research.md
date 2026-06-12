# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/zip_bf16_x4.c

## Purpose
This file validates `zip_bf16_x4` as an SME2 tuple interleave test for `bf16` elements with `x4` vectors. It checks that `svzip_*` / overloaded `svzip` calls lower to the expected `zip` instruction form and that awkward register groupings are normalized with explicit moves only when required.

## Important APIs/Data Structures
- Direct includes: `test_sme2_acle.h`.
- Macro-generated entry points: `zip_z0_z0`, `zip_z0_z4`, `zip_z4_z18`, `zip_z18_z23`, `zip_z23_z28`, `zip_z28_z0`.
- Key callable APIs are intrinsics `svzip_bf16_x4`, `svzip`.
- The expected low-level instruction vocabulary is anchored by `zip`, `ret`, `mov`.

## Control Flow
The file is mostly straight-line wrapper code: 6 small entry point(s) each perform one intrinsic operation and return. Variation comes from operand selection and, in some cases, one-step index arithmetic such as `mov`, `add`, or `sub` before the final instruction.

## Dependencies
- Quoted includes: `test_sme2_acle.h` is a direct local include.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Final verification: inline regex body checking.
