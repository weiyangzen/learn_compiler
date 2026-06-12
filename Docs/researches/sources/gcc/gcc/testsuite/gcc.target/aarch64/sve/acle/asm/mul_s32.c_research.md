# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_s32.c

## Purpose
This file validates signed 32-bit integer multiply lowering for SVE, including backend combines that replace some multiplies with cheaper predicated instructions. It is both an instruction-selection test and an optimization-regression test.

## Important APIs/Data Structures
Primary APIs are `svmul_s32_m`, `svmul_s32_z`, `svmul_s32_x`, their scalar forms `svmul_n_s32_*`, and overloaded `svmul_m`, `svmul_z`, `svmul_x`. The file also uses `svdup_s32`, `svptrue_b32`, and defines `MAXPOW` as `1ULL<<30`. Core data structures are `svint32_t`, scalar `int32_t`, and predicate/vector registers managed by the test macros.

## Control Flow
The file spans `_m`, `_z`, and `_x` modes with vector-vector, scalar-register, duplicated-constant, and immediate cases. Powers of two and `INT32_MIN` are expected to turn into `lsl`, multiplying by `1` becomes a no-op or `sel`, and multiplying by `-1` becomes `neg`. This file also includes extra duplicated `-1` coverage, making sure all-ones vectors and tied destinations still lower to the intended pattern.

## Dependencies
The source relies on `test_sve_acle.h` for `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`, and ACLE declarations. Assembly verification is controlled by the standard `check-function-bodies` DejaGnu directive.

## Integration Points
This test sits directly on the boundary between ACLE intrinsics and GCC’s SVE combine passes. It checks that immediate recognition, predicate mode, and register ties all survive long enough to produce the expected `mul`, `lsl`, `sel`, and `neg` forms.

## Risks
Backend combine changes can easily shuffle these cases between equivalent implementations, especially for `-1`, `1`, and power-of-two immediates. Because the file is large and heavily tied to canonical forms, even small register-allocation changes can trigger regex churn.

## Test/Build Signals
Success is a clean `check-function-bodies` pass across 67 generated tests. Common expected instructions are `mul`, `lsl`, `sel`, `neg`, `mov`, `movprfx`, and `ptrue`.
