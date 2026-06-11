# Research: sources/binutils-gdb/gas/testsuite/gas/mips/r5900-nollsc.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-nollsc.s`
Negative ISA-availability test: `stuff` emits `ll/sc/lld/scd` on R5900 under `.set noreorder/noat`, asserting these instructions must be rejected unless ISA level is overridden; study note is that ISA selection, not syntax, is the point.
