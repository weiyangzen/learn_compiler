# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_23.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_23.s`
Purpose: macro-driven negative coverage for instructions explicitly not allowed after predicated MOVPRFX. The `test_sametwo` and `test_samethree` macros expand `incp/decp/sqincp/sqdecp/clasta/clastb` across lane sizes. Integration role: broadens rule coverage with compact source. Risk/study note: macro expansion means one source line represents many diagnostics.
