# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-auto-3.c

## Purpose
Test C23 auto.  Invalid code. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `thread-local storage declarations`, `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `f`, `f2`, `f3`, `f4`, `f5`, `f6`.
- Named data structures: `struct s`, `union u`, `struct s2`, `union u2`, `enum e`, `struct s3`, `union u3`.
- Important macros, constants, or builtins referenced directly in source: `__SIZE_TYPE__`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 35 expected error annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 35 error annotations.
