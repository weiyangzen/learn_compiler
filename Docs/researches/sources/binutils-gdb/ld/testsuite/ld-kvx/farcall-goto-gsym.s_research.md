# Research: sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-goto-gsym.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-kvx/farcall-goto-gsym.s`
Purpose: huge-range `goto bar_gsym` to a global symbol in the same section; comments state no veneer should be inserted because `goto` must not clobber call-scratch regs. It is a negative veneer test.
