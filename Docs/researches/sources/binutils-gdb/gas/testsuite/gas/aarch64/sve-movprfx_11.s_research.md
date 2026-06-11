# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_11.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_11.s`
Purpose: positive case for unpredicated MOVPRFX followed by a predicated operation of different visible width. `movprfx z1, z0` then `neg z1.d, p0/m, z2.d` shows the unpredicated form can feed any allowed consumer width. Study note: this contrasts with predicated MOVPRFX, which is much stricter.
