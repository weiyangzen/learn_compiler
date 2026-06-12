# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_u64.c

## Purpose
This file tests unsigned 64-bit SVE multiply lowering with extra coverage for edge constants and duplicated all-ones sources. It is designed to catch regressions in both direct `mul` selection and constant-driven rewrites.

## Important APIs/Data Structures
Key APIs are `svmul_u64_m`, `svmul_u64_z`, `svmul_u64_x`, `svmul_n_u64_m`, `svmul_n_u64_z`, `svmul_n_u64_x`, and overloaded `svmul_m`, `svmul_z`, `svmul_x`. The file also uses `svdup_u64`, `svptrue_b64`, and defines `MAXPOW` as `1ULL<<63`. Important data structures are `svuint64_t` and scalar `uint64_t`.

## Control Flow
The test matrix covers vector-vector, scalar-register, duplicated-constant, and immediate multiplication in `_m`, `_z`, and `_x` modes. Multiplication by `2`, `4`, and `MAXPOW` is expected to become `lsl`; multiplication by `1` collapses away or becomes `sel`; and multiplication by all-ones becomes `neg`. This file also contains special duplicated `-1` vector forms that check whether GCC preserves the intended move-and-negate shape under tied destinations.

## Dependencies
The file includes `test_sve_acle.h` for its macros and declarations. Final validation is handled by the file’s `check-function-bodies` DejaGnu directive.

## Integration Points
This test connects ACLE unsigned multiply intrinsics to 64-bit SVE combine and register-allocation logic. It especially stresses the interaction between duplicated constants, predication mode, and the backend’s choice between canonical arithmetic equivalents.

## Risks
The all-ones and power-of-two cases are particularly vulnerable to backend combine changes, and the extra duplicated `-1` variants make this file more sensitive than the narrower unsigned tests. Register-allocation changes around tied destinations can also alter the `movprfx` or temporary-register pattern without changing semantics.

## Test/Build Signals
The primary signal is a passing `check-function-bodies` scan over 65 generated functions. Expected assembly includes `mul`, `lsl`, `sel`, `neg`, `mov`, `movprfx`, and `ptrue`.
