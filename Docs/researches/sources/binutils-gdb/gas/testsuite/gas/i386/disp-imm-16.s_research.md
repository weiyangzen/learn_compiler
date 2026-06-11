# Research: sources/binutils-gdb/gas/testsuite/gas/i386/disp-imm-16.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/disp-imm-16.s`
Purpose: 16-bit mode boundary test for displacement and immediate truncation/sign handling. It uses values near `0xffff` and beyond for memory displacements, EVEX memory operands, and immediates to `%cx`, checking how GAS diagnoses or folds them under `.code16`. Study note: paired lines intentionally step just past representable ranges.
