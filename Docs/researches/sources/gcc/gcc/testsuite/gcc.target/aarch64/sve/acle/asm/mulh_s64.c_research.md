# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulh_s64.c

## Purpose
This file tests signed 64-bit SVE high-half multiply. It ensures that `svmulh` intrinsics lower to `smulh` and preserve the expected predicate-mode setup.

## Important APIs/Data Structures
The main APIs are `svmulh_s64_m`, `svmulh_s64_z`, `svmulh_s64_x`, `svmulh_n_s64_m`, `svmulh_n_s64_z`, `svmulh_n_s64_x`, plus overloaded `svmulh_m`, `svmulh_z`, and `svmulh_x`. The macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`, and the key types are `svint64_t` and scalar `int64_t`.

## Control Flow
The file covers vector-vector, scalar-register, and immediate `11` operands across merge, zeroing, and `_x` predicate modes. It systematically checks tied and untied destination patterns and the `movprfx` sequences needed for zeroing or register reordering.

## Dependencies
This source depends on `test_sve_acle.h` and the standard DejaGnu `check-function-bodies` footer. No additional compile options are present.

## Integration Points
The file sits at the interface between ACLE `svmulh` APIs and the AArch64 SVE signed high-half multiply instruction. It verifies that all supported spellings funnel into the same backend instruction selection rules.

## Risks
64-bit high-half multiply can be affected by backend operand-typing mistakes or missed combines. The regexes also make tied and untied register behavior observable, so allocator churn may create noise if expectations are not updated carefully.

## Test/Build Signals
The build signal is a passing `check-function-bodies` match over 21 functions. Expected assembly includes `smulh`, `mov`, and `movprfx`.
