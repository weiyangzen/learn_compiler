# Research: sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hi16-orphan-addend.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/pcrel-hi16-orphan-addend.s`
Tests `auipc` with `%pcrel_hi(symbol + addend)` and `li` with `%pcrel_lo(symbol + addend)` where the addends are large and seemingly unmatched. The purpose is to make sure orphaned hi/lo relocations preserve addends rather than mispairing or dropping them.
