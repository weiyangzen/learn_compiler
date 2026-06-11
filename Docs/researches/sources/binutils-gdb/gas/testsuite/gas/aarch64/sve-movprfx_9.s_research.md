# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_9.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_9.s`
Purpose: invalid case where the instruction at `PC+4` is non-SVE (`mov x0, sp`). The later `neg` should not retroactively consume the prefix. Integration role: confirms exact adjacency requirements for MOVPRFX sequences.
