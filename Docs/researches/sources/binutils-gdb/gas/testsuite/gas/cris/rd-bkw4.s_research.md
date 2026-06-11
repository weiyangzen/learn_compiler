# Research: sources/binutils-gdb/gas/testsuite/gas/cris/rd-bkw4.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/rd-bkw4.s`
Purpose: large broken-word/readback fixture with many `.word .Lxxxx-.` entries, two distant landing labels, and a `jsr y`. It stresses secondary jump-table generation and disassembly stability in a realistic dense table. Integration role: dump-based verification of repaired word offsets.
