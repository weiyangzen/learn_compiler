# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_f32_notrap.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for 32-bit floating-point multiply under `-fno-trapping-math`. It verifies that typed and overloaded multiply intrinsics still lower to the expected `fmul` forms when trapping constraints are relaxed.

## Important APIs/Data Structures
The main entry points are `svmul_f32_m`, `svmul_f32_z`, `svmul_f32_x`, `svmul_n_f32_m`, `svmul_n_f32_z`, `svmul_n_f32_x`, plus overloaded aliases such as `svmul_m`, `svmul_z`, and `svmul_x`. Test generation is driven by `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD` from `test_sve_acle.h`. The important data shapes are `svfloat32_t`, scalar `float`, predicate `p0`, and vector registers `z0` to `z2`.

## Control Flow
The file is a matrix of `_m`, `_z`, and `_x` cases covering vector-vector, scalar-register, and scalar-immediate multiplies. It checks tied and untied register layouts, immediate constants `1`, `0.5`, and `2`, and fully-active `svptrue_b32` paths. The comment regexes encode whether GCC should emit direct `fmul`, seed the destination with `movprfx`, or materialize scalar constants with `fmov`.

## Dependencies
The source depends on `test_sve_acle.h` for ACLE declarations and test macros. It also depends on DejaGnu directives, especially `{ dg-additional-options "-fno-trapping-math" }` and `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`, to control compilation mode and post-build assembly matching.

## Integration Points
This test sits at the boundary between ACLE intrinsic spelling, GCC’s overload resolution, and AArch64 SVE instruction selection. It specifically validates that non-trapping floating-point mode still preserves the expected operand tie behavior and predicate-mode lowering.

## Risks
The main risk is backend drift around floating-point exception semantics: a change in how `-fno-trapping-math` interacts with multiply canonicalization could alter `movprfx` placement or constant handling without changing source behavior. Another risk is that tied and untied forms may start sharing code paths and lose the register-allocation distinctions the regexes are enforcing.

## Test/Build Signals
The primary signal is the `check-function-bodies` scan over 42 named test functions. Expected assembly markers include `fmul`, `fmov`, `mov`, `movprfx`, and `ptrue`.
