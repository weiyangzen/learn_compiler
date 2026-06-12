# Research: sources/gcc/gcc/testsuite/gcc.target/arc/sub_n-combine.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/sub_n-combine.c` is a compile-only ARC code-generation test for sub n combine. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O2 -fdump-rtl-combine".

## Important APIs/Data Structures
- Defined functions: `b1, b2, b3`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (b1, b2, b3). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-O2 -fdump-rtl-combine"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -fdump-rtl-combine"`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
