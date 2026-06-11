# Research: sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-1.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-reloc-1.s`
Branch-relocation test with four `b bar` instructions, plus optional `.set mips3` or `.set mips64r6` around `bar`. It checks relocation emission for repeated same-target branches across ISA settings and a very small callee body.
