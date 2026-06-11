# Research: sources/binutils-gdb/gas/testsuite/gas/iq2000/hazard5.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/iq2000/hazard5.s`
Purpose: hazard-warning case where `ldw %8` is followed by an `add` that overwrites `%8`. Dependencies/integration: tests whether write-after-load hazards are also diagnosed when the loaded value is not read. Risks/study notes: distinguishes data dependency from pipeline hazard policy.
