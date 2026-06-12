# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-attr-deprecated-1.c

## Purpose
Test C23 deprecated attribute: valid uses. Similar to tests from gnu23-attrs-1.c, but using the standard. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `f1`, `g`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`.
- Named data structures: `struct s2`, `enum e`, `union u`, `enum edep`, `union u2`, `struct s`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 13 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 13 warning annotations.
