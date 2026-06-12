# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-dfp-round.c

## Purpose
N1150 5.2: Conversions among decimal floating types and between

## Important APIs/Data Structures
- Functions/helpers: do_d64_to_d32, do_d128_to_d32, do_d128_to_d64, main, DFP_SETROUND
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128

## Control Flow
Runtime-driven test. Helper functions `do_d64_to_d32, do_d128_to_d32, do_d128_to_d64, DFP_SETROUND` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- Compiler options: -O0.
- Skip conditions: test is for emulation.
- Includes: dfp-dbg.h, dfp-round.h.

## Integration Points
- Consumes in-manifest helper/source fixtures: dfp-dbg.h, dfp-round.h.
- Exercises decimal floating-point runtime exception and rounding integration through libdfp/fenv-style hooks used by GCC's generated code.

## Risks
- These cases depend on exception flags or rounding state, so a backend that computes the right numeric result while mishandling fenv state will still be caught.
- Target support for decimal fenv hooks is a hard prerequisite; missing hooks change coverage into a skip.

## Test/Build Signals
- Active options: -O0.
- Skip rules test is for emulation.
