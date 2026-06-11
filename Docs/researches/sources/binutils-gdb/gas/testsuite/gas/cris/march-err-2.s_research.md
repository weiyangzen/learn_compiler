# Research: sources/binutils-gdb/gas/testsuite/gas/cris/march-err-2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/march-err-2.s`
Purpose: same as above, but with `--march=v10_v32`, which is a tempting substring mashup of valid names. It ensures exact option matching rather than prefix/substring acceptance. Study note: guards against sloppy architecture-name parsing.
