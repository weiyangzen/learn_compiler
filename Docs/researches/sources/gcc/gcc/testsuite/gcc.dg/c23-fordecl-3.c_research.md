# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-fordecl-3.c

## Purpose
Test for C99 declarations in for loops.  Test constraints are diagnosed with. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Key functions or symbols touched by the file: `foo`.
- Named data structures: `enum BAR`.
- Important macros, constants, or builtins referenced directly in source: `FOO`, `BAR`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths. In this file, loop constructs are part of the exercised syntax.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `-Wc11-c23-compat`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 7 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors -Wc11-c23-compat`.
- Diagnostic contract: 7 warning annotations.
