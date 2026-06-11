# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-4.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-4.s`
Tests `.t` suffixed PC-relative `la.t`/`lw.t` with explicit `nop`s between cases. The inserted nops make per-instruction disassembly easier to inspect and help catch incorrect branch/PC origin calculations for `.t` forms.
