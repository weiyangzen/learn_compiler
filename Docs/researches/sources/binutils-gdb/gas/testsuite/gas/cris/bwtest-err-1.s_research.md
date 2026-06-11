# Research: sources/binutils-gdb/gas/testsuite/gas/cris/bwtest-err-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/bwtest-err-1.s`
Purpose: negative broken-word overflow case where the secondary jump table itself becomes unreachable. The `funct` routine uses a primary jump table at `pjt`; `.space 32760,0xFF` pushes `far1/far2` too far, and the line is annotated for four overflow errors. Study note: comments explain line-number imprecision as a known BW diagnostics limitation.
