# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arch5tej.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch5tej.s`
Purpose: ARMv5TEJ coverage. Important symbols/config: `bxj` variants and `bkpt` with/without immediate. Dependencies: Jazelle-related opcode support and GAS extension allowing argumentless `bkpt`. Integration role: checks v5TEJ-only instructions plus GNU syntax extension. Risks/study: `bkpt` no-arg acceptance is explicitly called out.
