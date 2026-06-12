# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-binop.c

## Purpose
Touch tests that check for raising appropriate exceptions for binary

## Important APIs/Data Structures
- Functions/helpers: BINOP, main, binop_100, binop_101, binop_102, binop_200, binop_201, binop_202, binop_203, binop_204, and 28 more
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128
- Builtins used: __builtin_infd32, __builtin_infd64, __builtin_infd128

## Control Flow
Runtime-driven test. Helper functions `BINOP, binop_100, binop_101, binop_102, binop_200, binop_201, binop_202, binop_203, and 29 more` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- Skip conditions: test is for emulation.
- Includes: fe-check.h.

## Integration Points
- Consumes in-manifest helper/source fixtures: fe-check.h.
- Exercises decimal-floating builtins and generic builtin resolution in the front end and constant folder.

## Risks
- These cases depend on exception flags or rounding state, so a backend that computes the right numeric result while mishandling fenv state will still be caught.
- Target support for decimal fenv hooks is a hard prerequisite; missing hooks change coverage into a skip.

## Test/Build Signals
- Skip rules test is for emulation.
