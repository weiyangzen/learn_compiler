# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/stshh.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/stshh.s`
Minimal acceptance test for `stshh` with the memory-ordering qualifiers `keep` and `strm`. Its role is simply to ensure the mnemonic parses and the two policy keywords map to distinct encodings. Study note: because the file is tiny, any failure here likely points to mnemonic registration or qualifier parsing rather than operand-shape logic.
