# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsli-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vsli-bad.s`
Reject-list for `vsli`, rejecting `.64`, oversize shift counts, and illegal IT/VPST use. It exists because the insert-left immediate family has a different legal immediate domain from plain shifts.
