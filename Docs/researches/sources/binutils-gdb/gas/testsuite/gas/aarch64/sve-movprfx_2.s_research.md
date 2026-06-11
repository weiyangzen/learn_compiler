# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_2.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_2.s`
Purpose: invalid case where the prefixed destination `z1` is not used by the following SVE instruction. Integration role: checks that a prefix block must be consumed immediately and specifically. Study note: the consumer being an SVE instruction is insufficient if it targets another register.
