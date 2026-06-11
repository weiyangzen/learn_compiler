# Research: sources/binutils-gdb/gas/testsuite/gas/mt/badunsignedimmlow.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/badunsignedimmlow.s`
Purpose: rejects negative value for unsigned immediate field. Symbols/config: `andi R1,R2,#-1`. Integration role: signedness checking independent of width. Risks/study: catches semantic range error rather than syntax.
