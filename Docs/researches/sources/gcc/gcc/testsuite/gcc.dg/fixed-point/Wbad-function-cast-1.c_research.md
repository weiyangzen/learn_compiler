# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/Wbad-function-cast-1.c

## Purpose
This file is a GCC `gcc.dg` regression test for fixed-point extension semantics and conversions. It validates behavior at compile time rather than through a large standalone program.

## Important APIs/Data Structures
- Macro `FUNC` drives repeated test cases or expected constants.
- Macro `TEST` drives repeated test cases or expected constants.
- Function `FUNC()` is a direct compilation or runtime probe.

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
- Harness directives present: `dg-do`, `dg-options`, `dg-warning`.
- Key option lines: `/* { dg-options "-std=gnu99 -Wbad-function-cast" } */`.
