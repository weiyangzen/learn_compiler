# Research: sources/binutils-gdb/gas/testsuite/gas/arc/pcl-print.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/pcl-print.s`
Purpose: pretty-print and parser coverage for `pcl` as base register. Important symbols/config: `.cpu HS`, `ld`, `ld_s`, alternate operand ordering `[0x10,pcl]`. Dependencies: `pcl` register alias and canonical printer. Integration role: ensures assembler/disassembler preserve preferred `pcl` syntax. Risks/study: formatting, not semantics, is the focus.
