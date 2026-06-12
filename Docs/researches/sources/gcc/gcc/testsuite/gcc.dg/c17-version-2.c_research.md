# Research: sources/gcc/gcc/testsuite/gcc.dg/c17-version-2.c

## Purpose
Test __STDC_VERSION__ for C17.  Test -std=iso9899:2017. This is a compile-time `iso9899:2017` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Important macros, constants, or builtins referenced directly in source: `__STDC_VERSION__`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature. In this file, preprocessor conditionals gate the pass/fail result.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=iso9899:2017`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `iso9899:2017` semantics.

## Risks
The main risk is shallow positive coverage: successful compilation alone may not catch subtler optimizer or ABI regressions outside the exercised syntax path.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=iso9899:2017 -pedantic-errors`.
