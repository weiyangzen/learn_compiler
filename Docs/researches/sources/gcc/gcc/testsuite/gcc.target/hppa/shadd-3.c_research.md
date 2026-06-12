# Research: sources/gcc/gcc/testsuite/gcc.target/hppa/shadd-3.c

## Purpose
In this test we want to verify that combine canonicalizes the MULT into an ASHIFT which in turn allows postreload-gcse to find the common subexpression. Neither pass dumps stuff in a format that is particularly good for parsing here, so we count the shadd insns. More is not necessarily better in this test. If this test is too fragile over time we'll have to revisit the combine and/or postreload dumps. Note we have disabled delay slot filling to improve test stability. In practice, `sources/gcc/gcc/testsuite/gcc.target/hppa/shadd-3.c` is a codegen GCC testsuite case for the hppa target.

## Important APIs/Data Structures
- Defined functions: `SET_BIT, fix_bb_placements`.
- Named data structures, enums, or aliases: `sbitmap, struct simple_bitmap_def`.

## Control Flow
The source is organized as isolated helper bodies (SET_BIT, fix_bb_placements). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O2 -fno-delayed-branch"`.

## Integration Points
The main integration point is the HPPA backend, especially shift-add combines and register/mode arithmetic. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -fno-delayed-branch"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 1 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
