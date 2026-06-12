# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-static-assert-3.c

## Purpose
Test C11 static assertions.  Invalid assertions. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C11 static assertion declarations`.
- Key functions or symbols touched by the file: `f`.
- Named data structures: `struct s`.
- Important macros, constants, or builtins referenced directly in source: `__INT_MAX__`, `__SIZE_TYPE__`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths. In this file, loop constructs are part of the exercised syntax.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics. Diagnostic matching is part of the contract via 8 expected error annotations, 1 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11 -pedantic-errors`.
- Diagnostic contract: 8 error annotations, 1 warning annotations.
