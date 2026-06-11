# Research: sources/binutils-gdb/ld/testsuite/ld-arm/arm-be8.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-be8.s`
ARM BE8 mixed ARM/Thumb/data fixture. Defines ARM function `arm`, Thumb function `thumb`, a Thumb call `bl thumb`, and word data `0x12345678`. Integration role is testing BE8 instruction/data endianness handling and mapping symbols. Risk/study: mixed-state code in one section is the point.
