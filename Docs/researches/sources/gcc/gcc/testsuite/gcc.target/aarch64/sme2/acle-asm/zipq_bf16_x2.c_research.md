# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/zipq_bf16_x2.c

## Purpose
This file validates `zipq_bf16_x2` as an SME2 tuple interleave test for `bf16` elements with `x2` vectors. It checks that `svzipq_*` / overloaded `svzipq` calls lower to the expected `zip` tuple form, including the necessary move shuffles when source and destination groups overlap poorly.

## Important APIs/Data Structures
- Direct includes: `test_sme2_acle.h`.
- Macro-generated entry points: `zipq_z0_z0`, `zipq_z0_z4`, `zipq_z4_z18`, `zipq_z18_z23`, `zipq_z23_z28`, `zipq_z28_z0`, and 2 more.
- Key callable APIs are intrinsics `svzipq_bf16_x2`, `svzipq`, `svcreate2`, `svget2`.
- The expected low-level instruction vocabulary is anchored by `zipq`, `zip`, `ret`, `mov`.

## Control Flow
The file is mostly straight-line wrapper code: 8 small entry point(s) each perform one intrinsic operation and return. Variation comes from operand selection and, in some cases, one-step index arithmetic such as `mov`, `add`, or `sub` before the final instruction.

## Dependencies
- Quoted includes: `test_sme2_acle.h` is a direct local include.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.
- At least one case is already marked `xfail aarch64_big_endian`, so lane ordering and tuple interpretation are endianness-sensitive.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Final verification: inline regex body checking.
