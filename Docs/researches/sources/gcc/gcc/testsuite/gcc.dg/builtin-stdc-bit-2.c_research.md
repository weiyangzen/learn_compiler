# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stdc-bit-2.c

## Purpose
Testsuite role: `compile`. It is the negative compile-time conformance matrix for stdc bit builtin diagnostics.

## Important APIs/Data Structures
Enumerates invalid calls for every stdc bit builtin so the front end emits operand-type and arity diagnostics. Defined functions: foo, __builtin_stdc_leading_zeros, __builtin_stdc_leading_ones, __builtin_stdc_trailing_zeros, __builtin_stdc_trailing_ones, __builtin_stdc_first_leading_zero, __builtin_stdc_first_leading_one, __builtin_stdc_first_trailing_zero, and 7 more. Notable data/layout artifacts: structs S. Harness directives present: dg-do, dg-options, dg-error.

## Control Flow
All control flow is linear: a single function enumerates intentionally invalid calls so the front end must emit the expected diagnostics for each builtin family.

## Dependencies
Depends primarily on GCC builtin lowering and DejaGnu directive handling, with no extra headers beyond the translation unit.

## Integration Points
It exercises GCC's front-end type checking and builtin expansion for the stdc bit family; the positive file also validates runtime lowering and result types.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: '__builtin_stdc_leading_zeros' operand not an integral type, wrong number of arguments to '__builtin_stdc_leading_zeros', argument 1 in call to function '__builtin_stdc_leading_zeros' has boolean type, argument 1 in call to function '__builtin_stdc_leading_zeros' has enumerated type, argument 1 in call to function '__builtin_stdc_leading_zeros' has signed type, '__builtin_stdc_leading_ones' operand not an integral type, wrong number of arguments to '__builtin_stdc_leading_ones', argument 1 in call to function '__builtin_stdc_leading_ones' has boolean type, and 62 more.

## Test/Build Signals
Primary mode: compile.
