# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/data-reloc.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/data-reloc.s`
Purpose: tests data-section relocations of different widths and addends: `.word`, `.short`, and `.byte` against externals `ext1`-`ext3`. Symbol `a` anchors the emitted records. Integration role is relocation-kind and addend-range coverage; risk is truncation/overflow behavior for smaller widths.
