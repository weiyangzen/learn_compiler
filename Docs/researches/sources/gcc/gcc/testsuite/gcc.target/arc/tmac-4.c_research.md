# Research: sources/gcc/gcc/testsuite/gcc.target/arc/tmac-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/tmac-4.c` is a compile-only ARC code-generation test for tmac 4. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O3 -mbig-endian -mcpu=hs38".

## Important APIs/Data Structures
- Defined functions: `foo`.
- Named data structures or aliases: `struct a, struct b`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Direct compile options: `"-O3 -mbig-endian -mcpu=hs38"`. Skip conditions: `"" { ! { clmcpu } }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O3 -mbig-endian -mcpu=hs38"`.
- `dg-skip-if`: `"" { ! { clmcpu } }`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
