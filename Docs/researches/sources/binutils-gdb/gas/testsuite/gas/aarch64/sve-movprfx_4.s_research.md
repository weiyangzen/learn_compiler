# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_4.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_4.s`
Purpose: invalid dangling MOVPRFX block. The file ends after `movprfx z1, z0`, so the required immediate consumer never appears. Study note: checks end-of-input cleanup in prefix state tracking.
