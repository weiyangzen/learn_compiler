# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-call1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-call1.s`
ARM/Thumb interworking call/jump matrix from `_start`. It issues `bl`, `blx`, `b`, and conditional `blne` to ARM and Thumb targets, plus a local Thumb label. Integration role is relocation and interworking stub generation. Study note: pairs with `arm-call2.s` definitions.
