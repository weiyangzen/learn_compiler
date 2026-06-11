# Research: sources/binutils-gdb/gas/testsuite/gas/iq2000/hazard3.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/iq2000/hazard3.s`
Purpose: hazard-warning case tying a load to a subsequent `jal`/control-flow path. Dependencies/integration: checks whether the assembler treats link/control instructions as hazardous after loading `%31`. Risks/study notes: the loaded register is special-looking, so this case likely guards branch/link-specific hazard logic.
