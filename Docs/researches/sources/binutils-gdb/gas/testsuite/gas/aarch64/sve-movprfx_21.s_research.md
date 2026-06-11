# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_21.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_21.s`
Purpose: positive destructive-operation case. `add z1.s, p1/m, z1.s, z2.s` legally uses the prefixed destination as the destructive source where the instruction semantics require it. Study note: this is the core accepted pattern many negative cases are measured against.
