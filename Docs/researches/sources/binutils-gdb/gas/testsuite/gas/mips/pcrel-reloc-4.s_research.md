# Research: sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-4.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-4.s`
Much broader relocation test mixing classic `b`, r6 `bc`, `beqzc`, `lwpc`, `ldpc`, and `%pcrel_hi/%pcrel_lo` sequences, with optional reversed symbol order controlled by `ifdef reverse`. Its role is to validate relocation records and hi/lo pairing regardless of target order in the file.
