# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_s64.c

## Purpose
This file tests signed 64-bit SVE integer multiply and its expected optimizations. It verifies that GCC uses plain `mul` when needed and cheaper shift or negate forms when the source pattern allows it.

## Important APIs/Data Structures
The important APIs are `svmul_s64_m`, `svmul_s64_z`, `svmul_s64_x`, `svmul_n_s64_m`, `svmul_n_s64_z`, `svmul_n_s64_x`, and overloaded `svmul_m`, `svmul_z`, `svmul_x`. It also uses `svdup_s64`, `svptrue_b64`, and a local `MAXPOW` of `1ULL<<62`. Main data shapes are `svint64_t`, scalar `int64_t`, and predicate/register operands driven by the harness macros.

## Control Flow
The file covers vector-vector, scalar-register, duplicated-constant, and immediate multiplication across `_m`, `_z`, and `_x` modes. Multiplication by `2`, `4`, `MAXPOW`, and `INT64_MIN` is expected to become `lsl`, multiplying by `1` collapses away or becomes a predicated `sel`, and multiplying by `-1` becomes `neg`. Tied versus untied forms and fully-active `svptrue_b64` cases ensure the backend chooses the right `movprfx` behavior.

## Dependencies
`test_sve_acle.h` provides the macros and ACLE definitions used throughout the file. Final checking is handled by the embedded `check-function-bodies` directive.

## Integration Points
This file integrates ACLE intrinsic lowering with 64-bit SVE immediate-combine logic. It confirms that the compiler understands both arithmetic identities and predication rules strongly enough to select the exact expected assembly sequence.

## Risks
The 64-bit cases are especially sensitive to shift canonicalization because the file expects separate patterns for multiply-by-2, multiply-by-4, and very large powers of two. Regressions may appear as equivalent but differently arranged code, especially around `movprfx` and predicated no-op handling.

## Test/Build Signals
The primary signal is `check-function-bodies` success over 66 named functions. Expected instructions include `mul`, `lsl`, `sel`, `neg`, `mov`, `movprfx`, and `ptrue`.
