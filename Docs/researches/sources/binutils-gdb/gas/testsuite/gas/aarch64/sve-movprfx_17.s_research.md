# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_17.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_17.s`
Purpose: negative counterpart to `_16`. `fcvt z1.d, p1/m, z2.h` requires the prefixed destination to be the wider form, but `movprfx` used `z1.s`. Integration role: confirms GAS models per-instruction width rules rather than a generic “same register name is enough” rule.
