# Research: sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-nonplt.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-nonplt.s`
Defines IFUNC `foo` via `foo_resolver`; `bar` loads `foo` through GOT and loads `foo_addr` from data. Purpose is non-PLT IFUNC relocation behavior.
