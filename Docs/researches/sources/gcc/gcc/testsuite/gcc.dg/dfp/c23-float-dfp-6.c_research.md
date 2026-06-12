# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-float-dfp-6.c

## Purpose
Test DEC_NAN macro.  Runtime exceptions test, to verify NaN is

## Important APIs/Data Structures
- Functions/helpers: main, abort, exit
- Decimal types under test: _Decimal32

## Control Flow
Runtime-driven test. Helper functions `abort, exit` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- Compiler options: -std=c23.
- Effective-target requirements: fenv_exceptions.
- Includes: fenv.h, float.h.

## Integration Points
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- These cases depend on exception flags or rounding state, so a backend that computes the right numeric result while mishandling fenv state will still be caught.
- Target support for decimal fenv hooks is a hard prerequisite; missing hooks change coverage into a skip.

## Test/Build Signals
- Active options: -std=c23.
- Requires fenv_exceptions.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
