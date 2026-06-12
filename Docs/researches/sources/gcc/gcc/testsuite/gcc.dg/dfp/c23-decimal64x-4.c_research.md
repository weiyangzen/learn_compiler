# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-decimal64x-4.c

## Purpose
Test _Decimal64x in C23 mode - float.h macros.

## Important APIs/Data Structures
- Functions/helpers: main, __builtin_abort
- Macros: __STDC_WANT_IEC_60559_TYPES_EXT__, expr_has_type
- Decimal types under test: _Decimal64
- Builtins used: __builtin_abort

## Control Flow
Mixed compile-time and runtime coverage. File-scope `static_assert` checks validate types or constants before execution, then `main` runs value checks and calls `__builtin_abort` on the first mismatch.

## Dependencies
- DejaGnu mode: run }.
- Compiler options: -std=c23 -pedantic-errors.
- Includes: float.h.

## Integration Points
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Harness action: run }.
- Active options: -std=c23 -pedantic-errors.
- Runtime success is encoded as reaching program exit without `__builtin_abort`/`abort`.
