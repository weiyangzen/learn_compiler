# Research: sources/gcc/gcc/testsuite/gcc.target/arc/tph_addx.c

## Purpose
when compiling for size avoid the following peephole ------------------------------------------------------------- Pattern 1 : r0 = r1 << {i} r3 = r4/INT + r0 ;;and commutative || \/ add{i} r3,r4/INT,r1 -------------------------------------------------------------. In context, `sources/gcc/gcc/testsuite/gcc.target/arc/tph_addx.c` is a target-specific codegen test for the ARC GCC backend.

## Important APIs/Data Structures
- Defined functions: `g, h, i`.
- Named data structures or aliases: `a, b, struct c, struct e`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (g, h, i). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 1 assembly-related scans.

## Dependencies
Direct compile options: `"-Os"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-Os"`.
- `dg-final` checks: 1 parsed directives, including 1 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
