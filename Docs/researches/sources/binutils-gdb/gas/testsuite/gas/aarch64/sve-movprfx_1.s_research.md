# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_1.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_1.s`
Purpose: minimal valid MOVPRFX sequence. Configuration is explicit with `.text` and `.arch armv8-a+sve`; `movprfx z1.s, p1/m, z3.s` is immediately consumed by `neg z1.s, p1/m, z2.s`. Integration role: baseline “no diagnosis” case for predicated prefix blocks. Study note: predicate mode and destination width match exactly.
