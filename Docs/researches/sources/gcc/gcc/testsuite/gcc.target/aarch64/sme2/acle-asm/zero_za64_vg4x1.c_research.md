# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/zero_za64_vg4x1.c

## Purpose
This file checks SME2 zeroing of ZA64 tile groups for `vg4x1`. It exists to pin the exact `zero` instruction form used for the selected ZA group geometry.

## Important APIs/Data Structures
- Direct includes: `test_sme2_acle.h`.
- Macro-generated entry points: `zero_0`, `zero_w0`, `zero_w0p1`, `zero_w0p2`, `zero_w0p3`, `zero_w0p4`, and 6 more.
- Key callable APIs are intrinsics `svzero_za64_vg4x1`.
- Target-sensitive pragmas/attributes appear via `#pragma GCC target "+sme2p1"`.

## Control Flow
The file is mostly straight-line wrapper code: 12 small entry point(s) each perform one intrinsic operation and return. Variation comes from operand selection and, in some cases, one-step index arithmetic such as `mov`, `add`, or `sub` before the final instruction.

## Dependencies
- Quoted includes: `test_sme2_acle.h` is a direct local include.
- Compilation depends on explicit target feature selection: #pragma GCC target "+sme2p1".

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: `assemble`.
- Final verification: inline regex body checking.
