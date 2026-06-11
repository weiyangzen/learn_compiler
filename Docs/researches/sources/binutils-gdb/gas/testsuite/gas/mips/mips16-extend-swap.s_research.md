# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-extend-swap.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-extend-swap.s`
Purpose: tests how an `extend 0x123` prefix interacts with subsequent control-transfer instructions (`jal`, `jalx`, `jr`, `jalr`) under MIPS16/MIPS1. Integration role is ensuring any instruction swapping or special-case branch encoding does not detach the `extend` from the intended consumer.
