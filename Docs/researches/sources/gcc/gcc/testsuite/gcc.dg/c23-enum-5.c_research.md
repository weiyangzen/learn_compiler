# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-enum-5.c

## Purpose
Test C23 enumerations with values not representable in int.  Test. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Named data structures: `enum e1`, `enum e2`, `enum e3`, `enum e4`.
- Important macros, constants, or builtins referenced directly in source: `__LONG_LONG_MAX__`, `__INT_MAX__`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `-Wc11-c23-compat`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 3 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors -Wc11-c23-compat`.
- Diagnostic contract: 3 warning annotations.
