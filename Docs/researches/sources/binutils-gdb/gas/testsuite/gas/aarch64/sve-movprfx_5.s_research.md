# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_5.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_5.s`
Purpose: positive case proving a label between MOVPRFX and its consumer does not invalidate the sequence. `bar:` precedes a valid `neg z1.s, p0/m, z2.s`. Integration role: distinguishes labels from actual instruction/section-flow barriers.
