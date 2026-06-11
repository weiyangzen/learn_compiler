# Research: sources/binutils-gdb/gas/testsuite/gas/mt/badunsignedimmhigh.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/badunsignedimmhigh.s`
Purpose: rejects unsigned immediate above `0xFFFF`. Symbols/config: `andi R1,R2,#$10000`. Integration role: unsigned immediate range enforcement. Risks/study: uses `$` hex syntax.
