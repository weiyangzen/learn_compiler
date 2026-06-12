# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-unproto-1.c

## Purpose
Test compatibility of unprototyped and prototyped function types (C23 made. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Key functions or symbols touched by the file: `f1`, `f2`, `f3`, `f4`, `sqrtf`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics. Diagnostic matching is part of the contract via 4 expected error annotations, 1 expected warning annotations, 8 context message annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11 -pedantic-errors`.
- Diagnostic contract: 4 error annotations, 1 warning annotations, 8 message annotations.
