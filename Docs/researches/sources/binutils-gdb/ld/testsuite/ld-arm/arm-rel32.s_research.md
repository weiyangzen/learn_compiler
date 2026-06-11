# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-rel32.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-rel32.s`
ARM `R_ARM_REL32`-related fixture. Function `foo` branches to `foo(PLT)`, and `.data` stores `foo-.` plus an addended variant. Integration role is testing relative relocations in both code and data. Study note: combines PLT and raw expression forms.
