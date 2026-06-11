# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-delay-0.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-delay-0.s`
Tests PC-relative `la`/`lw` placed specifically in `jr` delay slots under `.set noreorder`. The critical detail is that the origin becomes `. - 3` in slot context; this file catches bugs in slot-aware PC calculation and scheduling assumptions.
