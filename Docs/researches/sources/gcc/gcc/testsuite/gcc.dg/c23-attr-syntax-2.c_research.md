# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-attr-syntax-2.c

## Purpose
Test C23 attribute syntax.  Test ignored attributes diagnosed. A GNU attribute that is valid in some contexts, but should be. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `g`, `h`.
- Named data structures: `struct UNK`, `union UNK`, `struct s3`, `struct s4`, `union u3`, `union u4`, `enum UNK`.
- Important macros, constants, or builtins referenced directly in source: `CTX`, `UNK`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths. In this file, loop constructs are part of the exercised syntax.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 35 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 35 warning annotations.
