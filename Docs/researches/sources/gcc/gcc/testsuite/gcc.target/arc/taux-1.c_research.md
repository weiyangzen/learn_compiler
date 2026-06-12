# Research: sources/gcc/gcc/testsuite/gcc.target/arc/taux-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/taux-1.c` is a compile-only ARC code-generation test for taux 1. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O1".

## Important APIs/Data Structures
- Defined functions: `foo, foo1, foo2`.
- Preprocessor macros: `__aux`.
- GCC attributes that materially affect behavior: `aux`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo, foo1, foo2). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 2 assembly-related scans.

## Dependencies
Direct compile options: `"-O1"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Attribute-driven tests depend on frontend parsing and backend honoring the exact attribute semantics.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O1"`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 2 counted scans, 0 negative scans, and 0 function-body regex checks.
