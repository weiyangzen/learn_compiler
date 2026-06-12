# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-align-1.c

## Purpose
Test C23 alignment support.  Test valid code. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `alignment specifiers and queries`, `complex arithmetic and type rules`.
- Included headers or local fixtures: `<stddef.h>`.
- Key functions or symbols touched by the file: `func`.
- Named data structures: `enum e`, `struct s`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
Headers or local include files: `<stddef.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 1 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Includes: `<stddef.h>`.
- Diagnostic contract: 1 warning annotations.
