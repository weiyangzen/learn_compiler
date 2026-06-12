# Research: sources/gcc/gcc/testsuite/gcc.target/arc/movh_cl-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/movh_cl-1.c` is a compile-only ARC code-generation test for movh cl 1. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-mcpu=nps400 -O2 -mbitops".

## Important APIs/Data Structures
- Defined functions: `blah, woof`.
- Named data structures or aliases: `struct thing`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (blah, woof). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Direct compile options: `"-mcpu=nps400 -O2 -mbitops"`. Skip conditions: `"" { ! { clmcpu } }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mcpu=nps400 -O2 -mbitops"`.
- `dg-skip-if`: `"" { ! { clmcpu } }`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
