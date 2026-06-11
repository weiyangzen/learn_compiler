# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_27.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_27.s`
Purpose: short regression around immediate floating move aliases after MOVPRFX. It pairs `movprfx z0, z1` with `fmov z0.s, p0/m, #1.0` and `fcpy z0.s, p0/m, #1.0`, likely checking both accepted spellings/aliases against prefixability. Study note: no comments, so the file mainly documents acceptance.
