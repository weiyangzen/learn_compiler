# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-thread-local-2.c

## Purpose
Test for _Thread_local in C11.  Test of invalid code. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `thread-local storage declarations`.
- Key functions or symbols touched by the file: `f`, `g`, `h`, `i`, `j`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics. Diagnostic matching is part of the contract via 17 expected error annotations, 4 context message annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11 -pedantic-errors`.
- Diagnostic contract: 17 error annotations, 4 message annotations.
