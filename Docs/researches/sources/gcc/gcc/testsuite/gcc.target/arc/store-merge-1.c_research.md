# Research: sources/gcc/gcc/testsuite/gcc.target/arc/store-merge-1.c

## Purpose
This tests checks if we use st w6,[reg] format. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/store-merge-1.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `sigemptyset2`.
- Named data structures or aliases: `sigset_t`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (sigemptyset2). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Direct compile options: `"-O3 -mll64"`. Effective-target prerequisites: `archs`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O3 -mll64"`.
- `dg-require-effective-target`: `archs`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
