# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-attr-fallthrough-2.c

## Purpose
Test C23 attribute syntax.  Invalid use of fallthrough attribute. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C23 attribute syntax and attribute placement rules`.
- Key functions or symbols touched by the file: `g`, `f`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths. In this file, switch dispatch is present in the exercised path; label and goto handling participate in parsing or control transfer.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `-Wextra`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 12 expected error annotations, 4 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors -Wextra`.
- Diagnostic contract: 12 error annotations, 4 warning annotations.
