# Research: sources/gcc/gcc/testsuite/gcc.target/arc/scc-ltu.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/scc-ltu.c` is a compile-only ARC code-generation test for scc ltu. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O2 -mcpu=em".

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 4 assembly-related scans.

## Dependencies
Direct compile options: `"-O2 -mcpu=em"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mcpu=em"`.
- `dg-final` checks: 4 parsed directives, including 4 raw scans, 0 counted scans, 2 negative scans, and 0 function-body regex checks.
