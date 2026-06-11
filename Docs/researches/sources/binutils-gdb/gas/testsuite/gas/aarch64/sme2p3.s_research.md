# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p3.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p3.s`
Positive SME2.3 acceptance test for `luti6` in `zt0`-based byte lookup forms and in halfword tuple forms that take vector-group indices like `{ z0-z1 }[0]`. Important coverage includes contiguous and strided tuple destinations, edge tuples near `z31`, and both scalar and multi-register lookup sources; integration role is parser/encoder validation for the new six-way LUT instruction. Study note: the halfword forms make the source-index group explicit in a way earlier LUT files do not.
