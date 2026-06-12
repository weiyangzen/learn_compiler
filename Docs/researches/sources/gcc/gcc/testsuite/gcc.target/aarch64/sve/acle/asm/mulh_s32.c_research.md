# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mulh_s32.c

## Purpose
This file validates signed 32-bit high-half multiply for SVE. It ensures that `svmulh` intrinsics lower to `smulh` with the right predication mode and operand arrangement.

## Important APIs/Data Structures
The primary APIs are `svmulh_s32_m`, `svmulh_s32_z`, `svmulh_s32_x`, `svmulh_n_s32_m`, `svmulh_n_s32_z`, `svmulh_n_s32_x`, and overloaded `svmulh_m`, `svmulh_z`, `svmulh_x`. The harness uses `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. Important data types are `svint32_t` and scalar `int32_t`.

## Control Flow
The file walks through `_m`, `_z`, and `_x` modes with vector-vector, scalar-register, and immediate `11` cases. Tied/untied layouts are represented explicitly in the regex comments so the backend must prove whether a `movprfx` seed is needed.

## Dependencies
`test_sve_acle.h` provides the macros and declarations. Final verification is performed by DejaGnu through `check-function-bodies`.

## Integration Points
This file integrates ACLE high-half multiply intrinsics with the signed SVE `smulh` instruction selector. It is also a consistency check that typed and overloaded forms share the same backend lowering path.

## Risks
Because high-half multiply is less common than plain `mul`, backend maintenance can accidentally regress these cases first. The assembly regexes are also sensitive to tied-destination decisions that may change with allocator updates.

## Test/Build Signals
Pass/fail comes from `check-function-bodies` across 21 generated tests. Expected instructions include `smulh`, `mov`, and `movprfx`.
