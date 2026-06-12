# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-generic-4.c

## Purpose
Test references to never-defined static functions in _Generic: allowed in. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C generic selection dispatch`.
- Key functions or symbols touched by the file: `ok1_c23`, `ok2_c23`, `ok3_c23`, `ok4_c23`, `ok5_c23`, `ok6`, `ok7`, `ok8`, `ok9`, `ok10`, `ok11`, `ok12`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics. Diagnostic matching is part of the contract via 7 expected error annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11 -pedantic-errors`.
- Diagnostic contract: 7 error annotations.
