# Research: sources/gcc/gcc/testsuite/gcc.dg/diagnostic-range-bad-return-2.c

## Purpose
This file is a GCC `gcc.dg` regression test for diagnostic formatting and source-location reporting.

## Important APIs/Data Structures
- Function `surplus_return_when_void_1()` is a direct compilation or runtime probe.
- Function `surplus_return_when_void_2()` is a direct compilation or runtime probe.

## Control Flow
The file defines focused helper routines that are compiled or analyzed directly by the DejaGnu harness. Compilation is expected to surface specific diagnostics at marked source locations, so control flow is secondary to token placement.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.

## Risks
- Diagnostic wording and type pretty-printing are brittle; legitimate message reformatting can break the test without a semantic regression.

## Test/Build Signals
- Harness directives present: `dg-options`, `dg-warning`, `dg-begin-multiline-output`, `dg-end-multiline-output`, `dg-error`.
- Key option lines: `/* { dg-options "-fdiagnostics-show-caret -Wreturn-local-addr" } */`.
