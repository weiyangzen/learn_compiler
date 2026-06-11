# Research: sources/binutils-gdb/gas/testsuite/gas/mips/noreorder.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/noreorder.s`
Regression-style file around `.set noreorder` with alignment, delayed loads, explicit `.word 0`, and comments describing cases that historically changed behavior. The integration role is to pin down scheduling/reordering bugs triggered by alignment and raw-data directives in a function body.
