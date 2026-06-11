# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-18a.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-18a.s`
Data relocation fixture storing `.dc.a foo` in `foo_ptr`. Integration role is testing relocations to hidden IFUNC aliases defined elsewhere. Study note: type line has `foo_ptrt` vs `foo_ptr`, suggesting intentional minimalism or a typo tolerated by the assembler.
