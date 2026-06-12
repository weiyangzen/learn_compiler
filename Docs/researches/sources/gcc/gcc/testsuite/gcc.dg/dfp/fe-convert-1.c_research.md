# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-convert-1.c

## Purpose
Check that appropriate exceptions are raised for conversions involving Conversions between decimal float types should raise an invalid

## Important APIs/Data Structures
- Functions/helpers: CONVERT, main, convert_100, convert_101, convert_102, convert_110, convert_111, convert_112, convert_120, convert_121, and 1 more
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
Runtime-driven test. Helper functions `CONVERT, convert_100, convert_101, convert_102, convert_110, convert_111, convert_112, convert_120, and 2 more` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- Skip conditions: test is for emulation.
- Includes: fe-check.h.

## Integration Points
- Consumes in-manifest helper/source fixtures: fe-check.h.
- Exercises decimal floating-point runtime exception and rounding integration through libdfp/fenv-style hooks used by GCC's generated code.

## Risks
- These cases depend on exception flags or rounding state, so a backend that computes the right numeric result while mishandling fenv state will still be caught.
- Target support for decimal fenv hooks is a hard prerequisite; missing hooks change coverage into a skip.

## Test/Build Signals
- Skip rules test is for emulation.
