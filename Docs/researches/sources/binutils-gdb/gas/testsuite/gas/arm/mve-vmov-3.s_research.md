# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmov-3.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmov-3.s`
Specialized positive coverage for paired-lane `vmov` forms that move two scalar registers to/from specific `q` lane pairs like `q1[2], q1[0]` and `q1[3], q1[1]`. This file exists because these signatures are unusual and alias-sensitive; study it for lane-pair legal patterns.
