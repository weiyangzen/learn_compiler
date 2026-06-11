# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-3.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-3.s`
Tests `.e` suffixed PC-relative `la.e`/`lw.e` under `.set noautoextend`. It targets limit-crossing behavior plus a named symbol `bar`; the risk is that the assembler illegally auto-extends or relaxes despite `noautoextend`.
