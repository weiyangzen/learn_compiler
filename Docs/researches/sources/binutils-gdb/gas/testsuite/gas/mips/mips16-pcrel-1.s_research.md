# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-1.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-1.s`
64-bit variant of the previous PC-relative test using `dla`/`ld`. It additionally pads some cases with `.insn` and `.fill` to keep alignment parity with MIPS16e2 output, so it is specifically about encoding-size and relocation behavior near `0x80`, `0x100`, and signed 16-bit boundaries.
