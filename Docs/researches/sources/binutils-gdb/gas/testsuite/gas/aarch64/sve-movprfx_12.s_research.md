# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_12.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_12.s`
Purpose: valid predicated MOVPRFX with zeroing form. `movprfx z1.s, p1/z, z3.s` followed by merging `neg z1.s, p1/m, z2.s` shows zeroing prefix can still legally pair with the next instruction when destination/predicate rules are satisfied. Integration role: tests a subtle accepted combination. Risk: easy area for over-restrictive diagnostics.
