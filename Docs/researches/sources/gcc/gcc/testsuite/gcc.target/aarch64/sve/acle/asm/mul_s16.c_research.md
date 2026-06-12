# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_s16.c

## Purpose
This file is a broad signed 16-bit integer multiply test for SVE ACLE. It checks not just plain `mul`, but also the optimizer’s expected strength reductions and merge/zero/`_x` predicate behavior.

## Important APIs/Data Structures
Important APIs include `svmul_s16_m`, `svmul_s16_z`, `svmul_s16_x`, `svmul_n_s16_m`, `svmul_n_s16_z`, `svmul_n_s16_x`, and overloaded `svmul_m`, `svmul_z`, `svmul_x`. The file also uses `svdup_s16` and `svptrue_b16`. Key data structures are `svint16_t`, scalar `int16_t`, predicate `p0`, and the local constant `MAXPOW` set to `1ULL<<14`.

## Control Flow
The file builds a large matrix across `_m`, `_z`, and `_x` forms with vector-vector, scalar-register, duplicated-constant, and immediate operands. Beyond plain `mul`, it expects powers of two and `INT16_MIN` to become `lsl`, multiplication by `1` to collapse to `ret` or `sel`, and multiplication by `-1` to become `neg`. `svptrue_b16` cases check the fully-active path, while tied and untied variants verify `movprfx` placement.

## Dependencies
`test_sve_acle.h` provides the intrinsic declarations and test macros such as `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. The only build-time checker is the DejaGnu `check-function-bodies` directive at the top of the file.

## Integration Points
This test ties ACLE front-end lowering to backend combine rules. It is not only checking correctness of `mul`, but also that GCC recognizes immediate patterns worth rewriting into shifts, selects, or negates under SVE predication.

## Risks
These tests are sensitive to optimization heuristics: a harmless change in canonicalization can alter whether GCC prefers `mul`, `lsl`, `sel`, or `neg`. The tied/untied cases are also a register-allocation contract, so backend refactoring may break the regexes without changing the arithmetic result.

## Test/Build Signals
The main signal is `check-function-bodies` over 63 generated functions. Expected instruction patterns include `mul`, `lsl`, `sel`, `neg`, `mov`, `movprfx`, and `ptrue`.
