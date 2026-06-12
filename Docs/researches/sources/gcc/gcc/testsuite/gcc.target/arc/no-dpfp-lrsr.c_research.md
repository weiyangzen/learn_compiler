# Research: sources/gcc/gcc/testsuite/gcc.target/arc/no-dpfp-lrsr.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/no-dpfp-lrsr.c` is a compile-only ARC code-generation test for no dpfp lrsr. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O2 -mdpfp -mno-dpfp-lrsr".

## Important APIs/Data Structures
- Defined functions: `f`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (f). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Direct compile options: `"-O2 -mdpfp -mno-dpfp-lrsr"`. Skip conditions: `"FPX cannot execute on ARC HS" { archs }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mdpfp -mno-dpfp-lrsr"`.
- `dg-skip-if`: `"FPX cannot execute on ARC HS" { archs }`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
