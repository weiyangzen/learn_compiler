# Research: sources/gcc/gcc/testsuite/gcc.target/arc/uncached-6.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/uncached-6.c` is a compile-only ARC code-generation test for uncached 6. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-O1".

## Important APIs/Data Structures
- Defined functions: `foox, barx`.
- Preprocessor macros: `RegRdSI, RegRdQI, RegRdHI, RegRdDI`.
- GCC attributes that materially affect behavior: `uncached`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foox, barx). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 5 assembly-related scans.

## Dependencies
Direct compile options: `"-O1"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Attribute-driven tests depend on frontend parsing and backend honoring the exact attribute semantics.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O1"`.
- `dg-final` checks: 5 parsed directives, including 5 raw scans, 5 counted scans, 0 negative scans, and 0 function-body regex checks.
