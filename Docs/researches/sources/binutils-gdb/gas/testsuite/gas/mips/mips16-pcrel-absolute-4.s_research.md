# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-4.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-absolute-4.s`
Exercises 32-bit `la`/`lw` against large absolute literals, a symbol alias `bar`, and addended forms like `bar + 0x2468`. This is mainly a relocation/classification test: absolute literal, absolute symbol, symbol-plus-small-addend, and symbol-plus-large-addend should not be conflated.
