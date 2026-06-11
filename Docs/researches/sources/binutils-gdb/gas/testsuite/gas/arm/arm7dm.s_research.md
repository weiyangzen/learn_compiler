# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm7dm.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm7dm.s`
Purpose: ARM7DM long multiply and MSR coverage. Important symbols/config: `smull/umull/smlal/umlal` with conditions and flags, plus `msr CPSR_x,#0`. Dependencies: ARM7DM opcode set and updated ARM ARM allowance for CPSR_x immediate. Integration role: regression for multiply family and one historically disputed MSR case. Risks/study: comment documents spec change.
