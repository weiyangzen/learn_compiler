# Research: sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel14.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel14.s`
Tests `%call16(bar)` plus a local-label `la` separated by an unrelated `addiu` to avoid load-delay macro artifacts. This isolates relocation generation from scheduler-inserted nops.
