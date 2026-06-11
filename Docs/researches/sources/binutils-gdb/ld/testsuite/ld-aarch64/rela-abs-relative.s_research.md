# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/rela-abs-relative.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/rela-abs-relative.s`
Data relocation fixture with object `a` holding constants and `local_foo + 0xca`. Integration role is testing absolute RELA handling for local symbol addends in writable data. Study note: placement of `local_foo` in `.rodata` makes the relocation nontrivial.
