# Research: sources/gcc/gcc/testsuite/gcc.target/arc/uncached-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/uncached-3.c` is a compile-only ARC code-generation test for uncached 3. It uses DejaGnu directives and assembly scans to pin down backend behavior under none.

## Important APIs/Data Structures
- Defined functions: `foo, bar`.
- Named data structures or aliases: `a`.
- GCC attributes that materially affect behavior: `uncached`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo, bar). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
The file depends primarily on GCC's target-specific testsuite driver and the backend being built with support for the architecture named in its path.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Attribute-driven tests depend on frontend parsing and backend honoring the exact attribute semantics.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
