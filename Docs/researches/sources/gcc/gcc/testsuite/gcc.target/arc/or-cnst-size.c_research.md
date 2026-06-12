# Research: sources/gcc/gcc/testsuite/gcc.target/arc/or-cnst-size.c

## Purpose
Tests to check if or instructions are emitted efficiently. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/or-cnst-size.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `check_bset1, check_bset2`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (check_bset1, check_bset2). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 2 assembly-related scans.

## Dependencies
Direct compile options: `"-Os"`. Effective-target prerequisites: `codedensity`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- `dg-options`: `"-Os"`.
- `dg-require-effective-target`: `codedensity`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
