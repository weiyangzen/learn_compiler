# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/export-class-data.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/export-class-data.s`
VAX ELF visibility test for data-like address materialization. Function `foo` uses `movab` on `protected_foo`, `hidden_foo`, and `internal_foo`, testing relocations for symbol addresses rather than calls. Integration complements the call variant. Risk/study: same visibility classes, different relocation category.
