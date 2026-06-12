# Research: sources/gcc/gcc/testsuite/gcc.target/arc/naked-1.c

## Purpose
Check that naked functions don't place arguments on the stack at optimisation level '-O0'. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/naked-1.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `__attribute__`.
- GCC attributes that materially affect behavior: `naked`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (__attribute__). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 4 assembly-related scans.

## Dependencies
Direct compile options: `"-O0"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Attribute-driven tests depend on frontend parsing and backend honoring the exact attribute semantics. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O0"`.
- `dg-final` checks: 4 parsed directives, including 4 raw scans, 0 counted scans, 3 negative scans, and 0 function-body regex checks.
