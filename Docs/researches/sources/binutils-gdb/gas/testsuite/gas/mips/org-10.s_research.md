# Research: sources/binutils-gdb/gas/testsuite/gas/mips/org-10.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/org-10.s`
Boundary test using `.org 0x10` plus a large `.space` before defining `bar/lbar`. It checks that a smaller explicit origin combined with padding still preserves correct branch relocation.
