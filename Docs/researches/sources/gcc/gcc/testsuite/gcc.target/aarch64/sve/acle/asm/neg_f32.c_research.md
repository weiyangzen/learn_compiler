# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/neg_f32.c

## Purpose
This file validates 32-bit floating-point SVE negate lowering. It ensures `svneg` intrinsics use `fneg` and preserve the correct predicate-mode setup.

## Important APIs/Data Structures
Key APIs are `svneg_f32_m`, `svneg_f32_z`, `svneg_f32_x`, and overloaded `svneg_m`, `svneg_z`, `svneg_x`. The harness macro is `TEST_UNIFORM_Z`, and the important data types are `svfloat32_t` plus `svptrue_b32`.

## Control Flow
The file covers tied and untied cases for `_m`, `_z`, and `_x` modes, then adds fully-active `svptrue_b32` checks. Regex comments capture when `movprfx` should appear for zeroing or destination decoupling.

## Dependencies
`test_sve_acle.h` provides the necessary macros and declarations. The final pass/fail signal comes from the file’s `check-function-bodies` directive.

## Integration Points
This test links ACLE floating-point unary negate with the SVE `fneg` instruction family. It confirms that typed and overloaded APIs converge on the same backend path.

## Risks
Changes in unary-operation canonicalization or register seeding can break the exact regexes while leaving semantics intact. The `ptrue` cases are also broad enough that they may not catch subtle instruction-quality regressions.

## Test/Build Signals
The file passes when `check-function-bodies` matches all 10 functions. Expected patterns include `fneg`, `mov`, `movprfx`, and `ptrue`.
