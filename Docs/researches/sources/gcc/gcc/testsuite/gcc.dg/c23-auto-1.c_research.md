# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-auto-1.c

## Purpose
Test C23 auto.  Valid code, compilation tests. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C generic selection dispatch`, `C23 `static_assert` keyword spelling`, `atomic-qualified types and `<stdatomic.h>` contracts`, `GNU `typeof` interactions with standard C modes`, `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `void`, `tf`.
- Named data structures: `struct s`, `struct s2`, `enum e`, `struct s3`, `struct b`, `struct t`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths. In this file, loop constructs are part of the exercised syntax.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 1 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 1 warning annotations.
