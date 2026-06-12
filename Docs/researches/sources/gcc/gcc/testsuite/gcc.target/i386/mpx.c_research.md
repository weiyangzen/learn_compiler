# Research: sources/gcc/gcc/testsuite/gcc.target/i386/mpx.c

## Purpose
{ dg-options "-mmpx" }. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/mpx.c` is an x86 GCC testsuite diagnostic case.

## Important APIs/Data Structures
- The file exposes little reusable API surface; the substantive contract is the top-level test pattern that the GCC harness compiles, runs, or diagnoses.

## Control Flow
There is little explicit runtime sequencing in the source. The meaningful flow is the testsuite pipeline: preprocess, compile under target-specific options, and compare diagnostics or emitted assembly against directives.

## Dependencies
Direct compile options: `"-mmpx"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Diagnostic-oriented cases also couple to frontend parsing and diagnostic formatting.

## Risks
Diagnostic cases are sensitive to wording, source locations, and optimization-dependent parser paths.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mmpx"`.
- Expected warnings: `"switch .-mmpx. is no longer supported" ""`.
- `dg-final` checks: 0 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
