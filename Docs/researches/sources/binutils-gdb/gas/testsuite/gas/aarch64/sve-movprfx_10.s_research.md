# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_10.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_10.s`
Purpose: invalid MOVPRFX usage where the following instruction changes destination element width. `movprfx z1.s, p1/M, z0.s` is followed by `neg z1.d, p1/m, z2.d`, so the prefixed destination no longer matches size. Integration role: enforces width-consistency diagnostics in prefix blocks. Risk: silent acceptance would make dependency tracking between prefix and consumer incorrect.
