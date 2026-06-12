# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-attr-syntax-1.c

## Purpose
Test C23 attribute syntax.  Basic tests of valid uses of empty. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `f`, `func`, `func2`, `func3`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature. In this file, loop constructs are part of the exercised syntax; switch dispatch is present in the exercised path; label and goto handling participate in parsing or control transfer.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics.

## Risks
The main risk is shallow positive coverage: successful compilation alone may not catch subtler optimizer or ABI regressions outside the exercised syntax path.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
