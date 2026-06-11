# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_14.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_14.s`
Purpose: invalid predicated MOVPRFX sequence due to predicate mismatch. `movprfx` uses `p1/m`, while `neg` uses `p0/m`. Integration role: validates that GAS carries predicate identity across the prefix-consumer pair, not just destination register identity.
