# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_15.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_15.s`
Purpose: invalid case where a predicated MOVPRFX is followed by an unpredicated instruction (`orr`). This checks the rule that predicated prefix blocks must be consumed by a compatible predicated SVE instruction at `PC+4`. Risk: accepting this would make MOVPRFX act like a general move, which is not the intended contract here.
