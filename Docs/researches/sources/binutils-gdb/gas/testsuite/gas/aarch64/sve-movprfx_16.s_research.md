# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_16.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_16.s`
Purpose: positive width-conversion special case. `movprfx z1.s, p1/m, z3.s` followed by `fcvt z1.s, p1/m, z2.h` shows a consumer where source and destination widths differ internally, but the prefixed destination width remains valid. Study note: this file marks `fcvt` as having special prefix-width handling.
