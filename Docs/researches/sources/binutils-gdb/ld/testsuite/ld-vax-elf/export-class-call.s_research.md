# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/export-class-call.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/export-class-call.s`
VAX ELF visibility/export-class call test. Function `foo` calls `protected_foo`, `hidden_foo`, and `internal_foo`. Integration checks how linker handles call relocations to symbols with non-default visibilities. Study note: the companion definition file supplies the visibility attributes.
