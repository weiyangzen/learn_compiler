# Research: sources/gcc/gcc/testsuite/gcc.target/arc/shlsi-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/shlsi-1.c` is a compile-only ARC code-generation test for shlsi 1. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O2 -mcpu=hs".

## Important APIs/Data Structures
- Defined functions: `shl1, shl2, shl3, shl4, shl5, shl6, shl7, shl8, shl9, shl10, and 21 more`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (shl1, shl2, shl3, shl4, shl5, shl6, shl7, shl8, and 23 more). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Direct compile options: `"-O2 -mcpu=hs"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mcpu=hs"`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
