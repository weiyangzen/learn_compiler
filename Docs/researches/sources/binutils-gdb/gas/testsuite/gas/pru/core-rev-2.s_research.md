# Research: sources/binutils-gdb/gas/testsuite/gas/pru/core-rev-2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pru/core-rev-2.s`
Purpose: feature-gating negative test for PRU core revision 2. Symbols/config: valid `xin`, invalid-for-v2? comment says `sxin` not available in V1, so likely this file targets v2 to contrast that. Integration role: checks revision-based availability transitions across related transfer instructions. Risks/study: comment suggests the expected assembler mode matters; the file alone is only half the story.
