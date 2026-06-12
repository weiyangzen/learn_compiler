# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/neg_f16.c

## Purpose
This file tests floating-point negate for 16-bit SVE vectors. It verifies that ACLE `svneg` calls lower to `fneg` with the correct merge, zeroing, and `_x` predicate semantics.

## Important APIs/Data Structures
The important APIs are `svneg_f16_m`, `svneg_f16_z`, `svneg_f16_x`, and overloaded `svneg_m`, `svneg_z`, `svneg_x`. The harness uses `TEST_UNIFORM_Z`. Important data shapes are `svfloat16_t` and `svptrue_b16`.

## Control Flow
The file covers tied and untied `_m` cases, tied and untied `_z` cases, and tied and untied `_x` cases. It ends with fully-active `svptrue_b16` coverage, where the regexes are intentionally looser and mainly assert that a `ptrue` path exists without unexpected extra control flow.

## Dependencies
The file includes `test_sve_acle.h` and uses the common DejaGnu `check-function-bodies` mechanism for validation.

## Integration Points
This file joins ACLE negate intrinsics with the SVE floating-point unary `fneg` instruction. It also checks that overloaded and typed spellings are consistent across all predicate modes.

## Risks
Unary operations often get canonicalized aggressively, so backend changes can alter `movprfx` setup without affecting semantics. The looser `ptrue` regexes also mean the file is better at catching gross regressions than exact fully-active code shape drift.

## Test/Build Signals
The main signal is a passing `check-function-bodies` scan over 10 functions. Expected assembly markers include `fneg`, `mov`, `movprfx`, and `ptrue`.
