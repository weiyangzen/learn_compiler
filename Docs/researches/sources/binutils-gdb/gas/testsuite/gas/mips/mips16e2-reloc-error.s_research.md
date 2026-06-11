# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-reloc-error.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-reloc-error.s`
Negative relocation test for MIPS16e2-only instructions such as `ext/ins`, `sync`, `ll/sc`-family, `cache/pref`, and `mfc0/mtc0` using `%lo(bar)` where plain immediates are required. It checks that relocation expressions are rejected even when the base opcode itself is valid.
