# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/zero_zt.c

## Purpose
This file is a focused SME2 state-management test for `svzero_zt(0)`. It verifies that the intrinsic lowers to a single `zero { zt0 }` instruction in a streaming-compatible, shared-`zt0` context.

## Important APIs/Data Structures
- Direct includes: `test_sme2_acle.h`.
- Macro-generated entry points: `zero_zt0`.
- Key callable APIs are intrinsics `svzero_zt`.
- The expected low-level instruction vocabulary is anchored by `zero`, `ret`.

## Control Flow
The file is mostly straight-line wrapper code: 1 small entry point(s) each perform one intrinsic operation and return. Variation comes from operand selection and, in some cases, one-step index arithmetic such as `mov`, `add`, or `sub` before the final instruction.

## Dependencies
- Quoted includes: `test_sme2_acle.h` is a direct local include.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Final verification: inline regex body checking.
