# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_22.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_22.s`
Purpose: invalid destructive-use overreach. `add z1.s, p1/m, z1.s, z1.s` uses the prefixed destination in more places than allowed. Integration role: ensures GAS distinguishes “required destructive source” from “arbitrary repeated source operand” usage.
