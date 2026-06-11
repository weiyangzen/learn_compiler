# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_20.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_20.s`
Purpose: invalid unpredicated MOVPRFX followed by an unpredicated SVE instruction that is not prefix-compatible. `add z1.s, z2.s, z2.s` lacks the destructive/merge pattern needed for legal prefix use. Risk: shows MOVPRFX legality depends on the consumer encoding shape, not only on SVE membership.
