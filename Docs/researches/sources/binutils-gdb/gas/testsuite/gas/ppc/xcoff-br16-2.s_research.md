# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-br16-2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-br16-2.s`
Purpose: XCOFF branch relocation with explicit addend. Symbols/config: `.extern c`, `bne c + 4`, `bnel c + 4`. Integration role: ensures addended branch targets are represented/diagnosed correctly. Risks/study: focused relocation-expression case.
