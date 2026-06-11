# Research: sources/binutils-gdb/gas/testsuite/gas/mt/badoffsethigh.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/badoffsethigh.s`
Purpose: rejects too-large signed branch offset. Symbols/config: `brlt R1,R2,$32768`. Integration role: range-check coverage for signed immediate/offset encoding. Risks/study: boundary is one past positive 16-bit signed max.
