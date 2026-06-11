# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_19.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_19.s`
Purpose: valid unpredicated MOVPRFX feeding a predicated destructive `add`. `movprfx z1, z3` then `add z1.s, p1/m, z1.s, z2.s` demonstrates that the unpredicated prefix is allowed before a merging predicated operation. Risk/study note: this is a useful contrast with predicated-prefix restrictions.
