# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-1.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-1.s`
Absolute-address test for 32-bit MIPS16 `la`/`lw` against a `.set bar, 0x1234` constant defined before use. This isolates how GAS treats absolute expressions versus section-relative symbols; risk is accidentally using PC-relative relocations where a plain absolute split is expected.
