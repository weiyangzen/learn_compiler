# Research: sources/gcc/gcc/testsuite/gcc.target/i386/large-data.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/large-data.c` is a compile-focused x86 backend regression for large data. It uses DejaGnu directives and assembly expectations under options such as "-O2 -mcmodel=large -mlarge-data-threshold=4".

## Important APIs/Data Structures
- File-scope state or operands under test: `rodata_a, data_a, bss_a`.

## Control Flow
There is little explicit runtime sequencing in the source. The meaningful flow is the testsuite pipeline: preprocess, compile under target-specific options, and compare diagnostics or emitted assembly against directives.

## Dependencies
Direct compile options: `"-O2 -mcmodel=large -mlarge-data-threshold=4"`. Effective-target prerequisites: `lp64`. Skip conditions: `"PR90698" "*-*-darwin*"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mcmodel=large -mlarge-data-threshold=4"`.
- `dg-require-effective-target`: `lp64`.
- `dg-skip-if`: `"PR90698" "*-*-darwin*"`.
- `dg-final` checks: 6 parsed directives, including 6 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
