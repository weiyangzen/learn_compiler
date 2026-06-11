# Research: sources/binutils-gdb/gas/testsuite/gas/pe/aligncomm-a.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/aligncomm-a.s`
Purpose: PE/COFF test for `.comm` plus `.drectve`-driven `-aligncomm`. Symbols/config: `_h/_i/_j/_k` commons without explicit alignment, then directive strings requesting alignments `5/4/3/2`. Integration role: checks linker-directive section interpretation versus default common alignment. Risks/study: separation between assembler `.comm` metadata and `.drectve` override is the point.
