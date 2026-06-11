# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_2-a.s`
Purpose: ARMv8.2-A RAS instruction and system-register coverage. Important symbols/config: `esb` in ARM/Thumb and macro-generated `mrc/mcr` accesses to many `p15` system registers. Dependencies: RAS extension opcode and cp15 register decode tables. Integration role: validates both instruction mnemonic and coprocessor register namespace additions. Risks/study: macro parameterization documents opcode fields.
