# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-attr-nodiscard-1.c

## Purpose
Test C23 deprecated attribute: valid uses. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `c1`, `__nodiscard__`, `cs1`, `cs2`, `cs3`, `cu1`, `cu2`, `ce1`, `ce2`, `ce1a`, `v`, `ok`.
- Named data structures: `struct reason`, `struct s1`, `struct s2`, `union reason`, `union u1`, `union u2`, `enum reason`, `enum e1`, `enum e2`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 16 expected warning annotations, 9 context message annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 16 warning annotations, 9 message annotations.
