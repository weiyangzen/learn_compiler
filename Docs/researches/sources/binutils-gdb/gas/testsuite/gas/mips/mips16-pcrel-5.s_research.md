# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-5.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-5.s`
Like `mips16-pcrel-4.s` but using unsuffixed `la`/`lw` under `.set noautoextend`. Its role is to confirm default MIPS16 PC-relative lowering obeys the no-autoextend policy across the same boundary cases and symbol reference `bar`.
