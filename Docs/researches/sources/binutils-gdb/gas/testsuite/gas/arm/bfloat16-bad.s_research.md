# Research: sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/bfloat16-bad.s`
Purpose: extensive negative BFloat16 instruction test. Important symbols/config: bad type specifiers, illegal conditions, out-of-range d/q regs, wrong argument classes, bad lane indices, non-Neon conversion misuse, and Thumb IT-block unpredictability. Dependencies: BFloat16 scalar/Neon parser, type-checker, condition restrictions, lane validator. Integration role: strong regression suite for newly added BF16 support. Risks/study: comments map each failure class clearly.
