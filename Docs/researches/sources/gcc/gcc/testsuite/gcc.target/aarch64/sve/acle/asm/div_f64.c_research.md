# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/div_f64.c

## Purpose
This file validates floating-point predicated division using `svdiv_f64_*` and scalar-divisor forms `svdiv_n_f64_*` on `svfloat64_t` vectors. It checks that GCC lowers these expressions to `fdiv/fdivr` forms with the expected `movprfx` behavior across merge, zeroing, and `x` predication styles.

## Important APIs/Data Structures
The file uses `svfloat64_t` vectors, scalar divisor values of type `double`, and helper macros such as `TEST_UNIFORM_Z` and the scalar-specific `TEST_UNIFORM_ZD`. The overloaded `svdiv_*` entry points are checked alongside the typed spellings so commutable lowering paths stay covered.

## Control Flow
The tests start with vector/vector divide in merge mode, move on to scalar-divisor merge cases, then repeat the same coverage for zeroing and `x` forms. Some untied zeroing and `x` cases allow either a direct divide or a commuted reverse-divide sequence, reflecting the fact that the backend may legally pick either instruction order when operands are interchangeable.

## Dependencies
The file includes `test_sve_acle.h` and uses the file-level `check-function-bodies` directive. It does not need extra target flags beyond the normal SVE configuration.

## Integration Points
This source exercises ACLE overload resolution, scalar-to-vector divisor materialization, predicated floating divide lowering, and backend handling of commutable operations with or without `movprfx`.

## Risks
The main risk is instability around commuted forms: a backend change may still compute the right value but stop using the expected `fdiv` or `fdivr` relationship or introduce extra copies. Scalar constant materialization, especially for values like `1`, is another common place for code-quality regressions.

## Test/Build Signals
The signal is purely the final `check-function-bodies` pass. The regex comments are intentionally written to allow multiple valid commuted sequences where the backend has freedom.

