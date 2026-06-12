# Research: sources/gcc/gcc/testsuite/gcc.target/arc/milli-1.c

## Purpose
Test if we restore correctly blink when using millicode. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/milli-1.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `foo, foo2`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo, foo2). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 5 assembly-related scans.

## Dependencies
Direct compile options: `"-Os -mmillicode"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-Os -mmillicode"`.
- `dg-final` checks: 5 parsed directives, including 5 raw scans, 0 counted scans, 3 negative scans, and 0 function-body regex checks.
