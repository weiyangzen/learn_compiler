# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-attr-syntax-7.c

## Purpose
Test C23 attribute syntax: use of __extension__ in C11 mode. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `g8`, `g9`, `g10`, `cases`.
- Important macros, constants, or builtins referenced directly in source: `FOO`, `BAR`, `JOIN`, `JOIN2`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature. In this file, switch dispatch is present in the exercised path.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `-Wc11-c23-compat`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics.

## Risks
The main risk is shallow positive coverage: successful compilation alone may not catch subtler optimizer or ABI regressions outside the exercised syntax path.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors -Wc11-c23-compat`.
