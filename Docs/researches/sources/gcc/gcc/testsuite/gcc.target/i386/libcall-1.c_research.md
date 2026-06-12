# Research: sources/gcc/gcc/testsuite/gcc.target/i386/libcall-1.c

## Purpose
Make sure that external refences for libcalls are generated even for indirect calls. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/libcall-1.c` is an x86 GCC testsuite codegen case.

## Important APIs/Data Structures
- The file exposes little reusable API surface; the substantive contract is the top-level test pattern that the GCC harness compiles, runs, or diagnoses.

## Control Flow
There is little explicit runtime sequencing in the source. The meaningful flow is the testsuite pipeline: preprocess, compile under target-specific options, and compare diagnostics or emitted assembly against directives.

## Dependencies
Direct compile options: `"-O2 -mcmodel=large"`. Skip conditions: `"PR90698" { *-*-darwin* }`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mcmodel=large"`.
- `dg-skip-if`: `"PR90698" { *-*-darwin* }`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `globl\t__divti3`.
