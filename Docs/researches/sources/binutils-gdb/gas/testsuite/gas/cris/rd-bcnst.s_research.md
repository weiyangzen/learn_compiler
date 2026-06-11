# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-bcnst.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bcnst.s`
Purpose: read/disassembly fixture for branch-to-constant forms (`bmi` to absolute-looking expressions). There is no harness annotation, so the file mainly feeds dump-based output comparison. Risk: semantics depend on how CRIS treats bare constants as branch targets.
