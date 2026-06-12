# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/builtin-snan-2.c

## Purpose
Test __builtin_nansd* functions.  Test requiring runtime exceptions

## Important APIs/Data Structures
- Functions/helpers: main, feclearexcept, abort, exit
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128
- Builtins used: __builtin_nansd, __builtin_nansd32, __builtin_nansd64, __builtin_nansd128

## Control Flow
Runtime-driven test. Helper functions `feclearexcept, abort, exit` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- DejaGnu mode: run }.
- Compiler options: none.
- Effective-target requirements: fenv_exceptions_dfp.
- Includes: fenv.h.

## Integration Points
- Exercises decimal-floating builtins and generic builtin resolution in the front end and constant folder.

## Risks
- These cases depend on exception flags or rounding state, so a backend that computes the right numeric result while mishandling fenv state will still be caught.
- Target support for decimal fenv hooks is a hard prerequisite; missing hooks change coverage into a skip.

## Test/Build Signals
- Harness action: run }.
- Active options: none.
- Requires fenv_exceptions_dfp.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
