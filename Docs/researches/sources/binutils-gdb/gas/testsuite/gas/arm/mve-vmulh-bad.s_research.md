# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmulh-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vmulh-bad.s`
Reject-list for `vmulh/vrmulh`, disallowing float, generic integer, and 64-bit forms plus IT/VPST misuse. It shows these high-half multiply instructions are only valid on signed/unsigned integer element types.
