# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-complit-7.c

## Purpose
Test C23 storage class specifiers in compound literals diagnosed with. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- The file is intentionally minimal and focuses on parser-visible syntax rather than rich APIs or user-defined data structures.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-Wc11-c23-compat`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 2 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -Wc11-c23-compat -pedantic-errors`.
- Diagnostic contract: 2 warning annotations.
