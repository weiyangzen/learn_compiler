# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-pcrel2.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-pcrel2.s`
Purpose: relaxation border-case matrix for CRIS PC-relative memory operands at 8/16/32-bit thresholds and across same/other sections. Labels `x1..x8`, `z`, and section `.text.other` create exact signed-boundary cases. Integration role: validates relaxer decisions around `127/128` and `32767/32768`.
