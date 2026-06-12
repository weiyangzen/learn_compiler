# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-noreturn-3.c

## Purpose
Test C11 _Noreturn.  Test _Noreturn on main, hosted. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C11 `_Noreturn` function specifier`.
- Key functions or symbols touched by the file: `exit`, `main`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`, `-fhosted`. Execution or semantic checks rely on external entry points and builtins including `exit`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics. Diagnostic matching is part of the contract via 1 expected error annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11 -pedantic-errors -fhosted`.
- Diagnostic contract: 1 error annotations.
- Runtime entry point present: `main`.
