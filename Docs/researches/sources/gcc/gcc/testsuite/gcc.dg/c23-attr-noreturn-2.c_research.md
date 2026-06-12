# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-attr-noreturn-2.c

## Purpose
Test C23 noreturn attribute: invalid contexts. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C11 `_Noreturn` function specifier`, `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `fn_with_dep_type`, `void`, `f`, `g`, `fx`, `g2`.
- Named data structures: `struct s2`, `enum e`, `union u2`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths. In this file, switch dispatch is present in the exercised path.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 29 expected error annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 29 error annotations.
