# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-pic-veneer.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-pic-veneer.s`
ARM-to-Thumb PIC veneer test. `_start` in ARM state branches to Thumb function `foo`. Integration role is ensuring the linker inserts the correct interworking veneer under PIC when a plain `b` crosses state. Study note: very small reproducer.
