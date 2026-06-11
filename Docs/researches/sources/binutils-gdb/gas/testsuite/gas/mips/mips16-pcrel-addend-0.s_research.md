# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-0.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-addend-0.s`
Tests `la`/`lw` against `bar + 0x1234` where `bar` is a local object defined after the function. Purpose is to validate addend-bearing relocations for local data symbols; the object metadata (`.type`, `.size`) keeps the symbol unmistakably data-like.
