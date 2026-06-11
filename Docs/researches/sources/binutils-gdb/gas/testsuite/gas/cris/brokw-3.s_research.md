# Research: sources/binutils-gdb/gas/testsuite/gas/cris/brokw-3.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/brokw-3.s`
Purpose: stress test for broken-word handling when the primary table has more entries than fit under a single short branch to the secondary table. It builds a rudimentary switch dispatch (`subs.b`, `bound.b`, `adds.w [pc+r0.w],pc`) and 43 `.word` offsets. Risk/study: comments note disassembler confusion around the table; the file is also a basic case-recognition test.
