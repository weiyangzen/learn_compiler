# Research: sources/binutils-gdb/gas/testsuite/gas/cris/continue.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/continue.s`
Purpose: line-continuation parser test using `@` to continue onto the next instruction while keeping a commented-out line inert. The live line `move.d r7,[r8]@ move.d r9,[r8]` must split, while the preceding commented line must not. Risk: purely lexical; no target-encoding depth here.
