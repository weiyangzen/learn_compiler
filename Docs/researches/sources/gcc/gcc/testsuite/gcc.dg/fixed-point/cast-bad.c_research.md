# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/cast-bad.c

## Purpose
This file is a GCC `gcc.dg` regression test for fixed-point extension semantics and conversions. It validates behavior at compile time rather than through a large standalone program.

## Important APIs/Data Structures
- Macro `CAST` drives repeated test cases or expected constants.
- Named type `struct s` is part of the test surface.
- Named type `union u` is part of the test surface.
- Named type `struct ssf` is part of the test surface.
- Named type `struct sf` is part of the test surface.
- Named type `struct slf` is part of the test surface.

## Control Flow
The file defines focused helper routines that are compiled or analyzed directly by the DejaGnu harness. Compilation is expected to surface specific diagnostics at marked source locations, so control flow is secondary to token placement.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.

## Risks
- Diagnostic wording and type pretty-printing are brittle; legitimate message reformatting can break the test without a semantic regression.
- Fixed-point support varies by target and mode configuration, so missing extension support can mask or skew failures.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-options`, `dg-error`.
- Key option lines: `/* { dg-options "-std=gnu99" } */`.
