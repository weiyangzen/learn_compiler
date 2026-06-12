# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/builtin-snan-1.c

## Purpose
Test __builtin_nansd* functions.  Test not requiring runtime

## Important APIs/Data Structures
- Functions/helpers: main, abort, exit
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128
- Builtins used: __builtin_nansd, __builtin_nansd32, __builtin_nansd64, __builtin_nansd128, __builtin_isnan

## Control Flow
Runtime-driven test. Helper functions `abort, exit` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- Compiler options: none.

## Integration Points
- Exercises decimal-floating builtins and generic builtin resolution in the front end and constant folder.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Active options: none.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
