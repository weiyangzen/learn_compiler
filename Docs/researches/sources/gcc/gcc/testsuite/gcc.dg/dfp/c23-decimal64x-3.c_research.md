# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-decimal64x-3.c

## Purpose
Test _Decimal64x in C23 mode - builtins.

## Important APIs/Data Structures
- Functions/helpers: main, __builtin_abort
- Decimal types under test: _Decimal64
- Builtins used: __builtin_infd64x, __builtin_nand64x, __builtin_nansd64x, __builtin_fabsd64x, __builtin_isinf, __builtin_isnan, __builtin_abort

## Control Flow
Runtime-driven test. Helper functions `__builtin_abort` isolate the conversion or classification operation under test; `main` feeds boundary values through them and aborts if any result or exception state differs from the expected one.

## Dependencies
- Compiler options: -std=c23 -pedantic-errors.

## Integration Points
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Active options: -std=c23 -pedantic-errors.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
