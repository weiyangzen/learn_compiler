# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-c_li-foo.s

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-c_li-foo.s`
Purpose: RV64 assembly function whose prologue includes compressed immediate instructions before saving `ra`/`fp`. Important symbols are `foo` and the `call bar@plt`; the core risk under test is whether GDB’s prologue unwinder recognizes `c.li` and `c.lui` as non-frame-setup instructions instead of getting confused before the save slots are established.
