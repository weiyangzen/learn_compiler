# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-1.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-1.s`
Positive SME2.1 test for `movaz` between ZA tiles (`ZA0V`, `ZA0H`, etc.) and 2- or 4-register vector tuples. It covers vertical and horizontal tile banks, widths `.b/.h/.s/.d`, multiple ZA bank numbers, and legal row/column subranges; this exercises the new SME2.1 tile-to-tuple transfer syntax. Study note: the varying column slices show how tile element width determines the legal subrange size.
