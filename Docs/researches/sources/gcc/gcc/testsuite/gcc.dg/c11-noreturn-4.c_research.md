# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-noreturn-4.c

## Purpose
Test C11 _Noreturn.  Test _Noreturn on main, freestanding. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C11 `_Noreturn` function specifier`.
- Key functions or symbols touched by the file: `exit`, `main`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`, `-ffreestanding`. Execution or semantic checks rely on external entry points and builtins including `exit`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics.

## Risks
The main risk is shallow positive coverage: successful compilation alone may not catch subtler optimizer or ABI regressions outside the exercised syntax path.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11 -pedantic-errors -ffreestanding`.
- Runtime entry point present: `main`.
