# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/composite-type.c

## Purpose
This file is a GCC `gcc.dg` regression test for fixed-point extension semantics and conversions. It validates behavior at compile time rather than through a large standalone program.

## Important APIs/Data Structures
- Macro `FIXED_POINT_COMPOSITE_DECL` drives repeated test cases or expected constants.
- Macro `FIXED_POINT_COMPOSITE_TEST` drives repeated test cases or expected constants.
- Function `main()` is a direct compilation or runtime probe.

## Control Flow
Execution flows through `main`, which drives the semantic check and aborts on a mismatch. Compilation is expected to surface specific diagnostics at marked source locations, so control flow is secondary to token placement.

## Dependencies
- Execution is gated by target predicates, so coverage depends on the active GCC testsuite board and effective-target support.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.

## Risks
- Diagnostic wording and type pretty-printing are brittle; legitimate message reformatting can break the test without a semantic regression.
- Fixed-point support varies by target and mode configuration, so missing extension support can mask or skew failures.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-options`, `dg-error`, `dg-message`.
- Key option lines: `/* { dg-options "-std=gnu99 -O -Wall -Wno-unused -ftrack-macro-expansion=0 -Wno-array-parameter" } */`.
