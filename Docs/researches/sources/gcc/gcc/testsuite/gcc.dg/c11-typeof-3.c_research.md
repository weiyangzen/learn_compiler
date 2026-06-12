# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-typeof-3.c

## Purpose
Test GNU extensions __typeof__ and __typeof_unqual__.  Invalid code. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C11 `_Noreturn` function specifier`.
- Key functions or symbols touched by the file: `ok`, `also_ok`, `not_defined`, `also_not_defined`, `nf1`, `__attribute__`, `fg`, `void`, `abort`, `fg2`, `fg2a`, `fg3`.
- Named data structures: `struct s`, `union u`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`. Execution or semantic checks rely on external entry points and builtins including `abort`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics. Diagnostic matching is part of the contract via 22 expected error annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11 -pedantic-errors`.
- Diagnostic contract: 22 error annotations.
