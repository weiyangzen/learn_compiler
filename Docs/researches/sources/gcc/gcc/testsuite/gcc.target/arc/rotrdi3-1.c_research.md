# Research: sources/gcc/gcc/testsuite/gcc.target/arc/rotrdi3-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/rotrdi3-1.c` is a compile-only ARC code-generation test for rotrdi3 1. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O2".

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 3 assembly-related scans.

## Dependencies
Direct compile options: `"-O2"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2"`.
- `dg-final` checks: 3 parsed directives, including 3 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
