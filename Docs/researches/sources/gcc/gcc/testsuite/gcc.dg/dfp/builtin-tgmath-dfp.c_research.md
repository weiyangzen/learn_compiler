# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/builtin-tgmath-dfp.c

## Purpose
Test __builtin_tgmath: valid uses, decimal floating-point types.

## Important APIs/Data Structures
- Functions/helpers: abort, test_1, CHECK_CALL, test_2, test_3, test_4, test_5, test_6, test_7, main, and 1 more
- Macros: CHECK_CALL, t1v, t2v, t3v, t4v, t5v, t6v, t7v
- Decimal types under test: _Decimal32, _Decimal64, _Decimal128
- Builtins used: __builtin_tgmath

## Control Flow
Runtime-driven test. Helper functions `abort, test_1, CHECK_CALL, test_2, test_3, test_4, test_5, test_6, and 2 more` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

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
