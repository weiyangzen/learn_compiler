# Research: sources/gcc/gcc/testsuite/gcc.target/arc/mult-cmp0.c

## Purpose
mpy.f r1,r0,r1 mov_s r0,5 ;3 j_s.d [blink] mov.ne r0,r1. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/mult-cmp0.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `ubar, bar, ufoo, foo`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (ubar, bar, ufoo, foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 4 assembly-related scans.

## Dependencies
Direct compile options: `"-O1"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O1"`.
- `dg-final` checks: 4 parsed directives, including 4 raw scans, 4 counted scans, 0 negative scans, and 0 function-body regex checks.
