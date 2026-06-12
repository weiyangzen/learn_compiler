# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulx_f16.c

## Purpose
This file tests 16-bit floating-point exact multiply (`fmulx`) for SVE ACLE. It verifies that typed and overloaded `svmulx` intrinsics lower to `fmulx` across predicate modes and scalar forms.

## Important APIs/Data Structures
The main APIs are `svmulx_f16_m`, `svmulx_f16_z`, `svmulx_f16_x`, `svmulx_n_f16_m`, `svmulx_n_f16_z`, `svmulx_n_f16_x`, plus overloaded `svmulx_m`, `svmulx_z`, and `svmulx_x`. Harness macros are `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD`. Important data types are `svfloat16_t`, scalar `__fp16`, and `svptrue_b16`.

## Control Flow
The file covers vector-vector multiplies, scalar-register multiplies through `h4`, immediate constants `1`, `0.5`, and `2`, and `_m`, `_z`, and `_x` predicate modes. Tied and untied cases check `movprfx` behavior, while fully-active `svptrue_b16` cases ensure GCC does not introduce unnecessary predicate setup beyond what the regex allows.

## Dependencies
The file depends on `test_sve_acle.h` and the standard DejaGnu `check-function-bodies` rule. No extra compile flags are present.

## Integration Points
This test connects ACLE `svmulx` APIs to the SVE `fmulx` instruction, distinct from ordinary `fmul`. It also verifies that scalar-register and immediate forms share the same backend lowering expectations as the vector-vector cases.

## Risks
`fmulx` is less common than `fmul`, so it is vulnerable to backend coverage gaps or accidental folding into the wrong floating-point opcode. The immediate and scalar forms also depend on predictable `fmov` materialization and register-tie behavior.

## Test/Build Signals
The main signal is `check-function-bodies` success across 42 generated functions. Expected instructions include `fmulx`, `fmov`, `mov`, `movprfx`, and `ptrue`.
