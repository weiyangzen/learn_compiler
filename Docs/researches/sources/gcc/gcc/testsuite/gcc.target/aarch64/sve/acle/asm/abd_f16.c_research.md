# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/abd_f16.c

## Purpose
This file is a direct SVE ACLE assembler-pattern test for floating-point absolute difference. It checks tied, untied, masked, zeroing, and scalar-immediate forms so that ACLE overload resolution and `movprfx` placement stay stable.

## Important APIs/Data Structures
- Direct includes: `test_sve_acle.h`.
- Macro-generated entry points: `abd_f16_m_tied1`, `abd_f16_m_tied2`, `abd_f16_m_untied`, `abd_h4_f16_m_tied1`, `abd_h4_f16_m_untied`, `abd_1_f16_m_tied1`, and 43 more.
- Key callable APIs are intrinsics `svabd_f16_m`, `svabd_m`, `svabd_n_f16_m`, `svabd_f16_z`, `svabd_z`, `svabd_n_f16_z`, and 4 more.
- The expected low-level instruction vocabulary is anchored by `abd`, `fabd`, `ret`, `mov`, `movprfx`, `fmov`, and 2 more.

## Control Flow
The file is mostly straight-line wrapper code: 49 small entry point(s) each perform one intrinsic operation and return. Variation comes from operand selection and, in some cases, one-step index arithmetic such as `mov`, `add`, or `sub` before the final instruction.

## Dependencies
- Quoted includes: `test_sve_acle.h` is a direct local include.

## Integration Points
The source is wired into the GCC testsuite through `check-function-bodies`, so the regex comments immediately above each function are the primary specification for backend output.

## Risks
- The test is intentionally sensitive to exact code shape. Benign backend rewrites, register-allocation differences, or mnemonic spelling changes can break it.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Final verification: inline regex body checking.
