# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/neg_f64.c

## Purpose
This file tests 64-bit floating-point SVE negate lowering. It validates that ACLE negate intrinsics generate `fneg` with the expected predicate-mode and destination-tie behavior.

## Important APIs/Data Structures
The central APIs are `svneg_f64_m`, `svneg_f64_z`, `svneg_f64_x`, and overloaded `svneg_m`, `svneg_z`, `svneg_x`. The file uses `TEST_UNIFORM_Z`, `svfloat64_t`, and `svptrue_b64`.

## Control Flow
The file exercises `_m`, `_z`, and `_x` predicate modes in tied and untied configurations, then adds fully-active `svptrue_b64` coverage. Regex comments capture the required `movprfx` setup for zeroing and untied destinations.

## Dependencies
The file depends on `test_sve_acle.h` and the usual DejaGnu `check-function-bodies` assembly matcher.

## Integration Points
This test integrates ACLE unary floating-point negate with AArch64 SVE `fneg`. It confirms consistency between typed and overloaded intrinsic entry points.

## Risks
The main risk is backend drift in unary-op lowering or register setup, especially around `movprfx`. The looser `ptrue` checks may miss smaller code-generation quality changes.

## Test/Build Signals
The primary signal is `check-function-bodies` success over 10 functions. Expected assembly markers are `fneg`, `mov`, `movprfx`, and `ptrue`.
