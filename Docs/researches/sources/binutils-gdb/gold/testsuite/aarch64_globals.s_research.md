# Research: sources/binutils-gdb/gold/testsuite/aarch64_globals.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_globals.s`
Defines absolute symbols `abs_0x1234`, `abs_0x11000`, `abs_0x45000`, and `abs_0x3600010000` via assembler equates. It is pure relocation input for AArch64 tests, mainly feeding `aarch64_relocs.s`; the chosen values span multiple 16-bit slices, so study it as boundary data for `MOV{Z,K}` relocation extraction.
