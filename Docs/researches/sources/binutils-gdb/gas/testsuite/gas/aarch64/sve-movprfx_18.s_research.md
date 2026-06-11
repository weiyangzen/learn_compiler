# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_18.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_18.s`
Purpose: invalid case where predicated MOVPRFX is followed by an unpredicated immediate `add`. It reinforces that the next instruction must itself be a compatible predicated SVE consumer. Study note: the failure is about instruction class, not destination register reuse.
