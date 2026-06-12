# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-iseqsig-3.c

## Purpose
Provides the `long double` version of the `__builtin_iseqsig` runtime regression, covering value equality and `FE_INVALID` behavior for long-double operands.

## Important APIs/Data Structures
`ftrue` and `ffalse` are the same wrappers seen in the float and double cases, specialized for `long double`. `main` uses `volatile long double` variables and the long-double NaN/infinity builtin constructors.

## Control Flow
`main` executes the same scenario list as the other `iseqsig` tests: zeros, unequal finite numbers, infinities, quiet NaNs, and signaling NaNs. Each comparison is followed by explicit `fetestexcept` validation and exception clearing where needed.

## Dependencies
The file depends on `<fenv.h>`, `-fsignaling-nans`, IEEE options, and the `fenv_exceptions_long_double` target capability.

## Integration Points
It closes the precision matrix for `__builtin_iseqsig`, ensuring long-double lowering preserves both semantic results and invalid-exception behavior.

## Risks
Long-double representation differences across targets make this variant especially sensitive to backend and libm details. The existing PowerPC xfail shows known portability friction.

## Test/Build Signals
`dg-do run` requires successful execution with long-double exception tracking. The dedicated effective-target requirement is the main build signal differentiating this file from the float and double variants.
