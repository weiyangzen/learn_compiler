# Research: sources/gcc/gcc/testsuite/gcc.target/arc/tmac-3.c

## Purpose
The compiler will assign r1r2 as a DI register, but it doesn't fit the macd operation, hence we need to fall back on the mac instruction. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/tmac-3.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `b`.
- Named data structures or aliases: `myint64_t`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (b). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Direct compile options: `"-mcpu=hs38 -Os"`. Skip conditions: `"" { ! { clmcpu } }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mcpu=hs38 -Os"`.
- `dg-skip-if`: `"" { ! { clmcpu } }`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
