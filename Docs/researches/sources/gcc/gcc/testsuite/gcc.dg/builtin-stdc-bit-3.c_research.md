# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-stdc-bit-3.c

## Purpose
Testsuite role: `compile`. It checks that plain `char` arguments are rejected even when `char` is unsigned by default.

## Important APIs/Data Structures
Checks the special diagnostic path for `char` arguments under `-funsigned-char`. Defined functions: foo. Harness directives present: dg-do, dg-options, dg-error.

## Control Flow
A single helper performs one invalid call per builtin family. There is no runtime path; success is purely diagnostic.

## Dependencies
Harness dependencies: dg-options=-funsigned-char.

## Integration Points
It exercises GCC's front-end type checking and builtin expansion for the stdc bit family; the positive file also validates runtime lowering and result types.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: argument 1 in call to function '__builtin_stdc_leading_zeros' has 'char' type, argument 1 in call to function '__builtin_stdc_leading_ones' has 'char' type, argument 1 in call to function '__builtin_stdc_trailing_zeros' has 'char' type, argument 1 in call to function '__builtin_stdc_trailing_ones' has 'char' type, argument 1 in call to function '__builtin_stdc_first_leading_zero' has 'char' type, argument 1 in call to function '__builtin_stdc_first_leading_one' has 'char' type, argument 1 in call to function '__builtin_stdc_first_trailing_zero' has 'char' type, argument 1 in call to function '__builtin_stdc_first_trailing_one' has 'char' type, and 6 more.

## Test/Build Signals
Primary mode: compile. Key options: -funsigned-char.
