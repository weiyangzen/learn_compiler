# Research: sources/gcc/gcc/testsuite/gcc.target/arc/nps400-cpu-flag.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/nps400-cpu-flag.c` is a compile-only ARC code-generation test for nps400 cpu flag. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-mcpu=nps400".

## Important APIs/Data Structures
- The file is mostly declarative; its main API surface is the surrounding DejaGnu directives plus any top-level expressions compiled by GCC.

## Control Flow
There is little explicit runtime flow in the source. The meaningful sequence is the testsuite pipeline: preprocess the file, compile it with the requested target flags, then compare emitted assembly or diagnostics against the embedded expectations.

## Dependencies
Direct compile options: `"-mcpu=nps400"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mcpu=nps400"`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
