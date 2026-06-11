# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/asi-arch-error.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/asi-arch-error.s`
Purpose: negative test that an ASI requiring a newer architecture is rejected. Important symbols/config: single `ldda [%g0] #ASI_FL16_P, %f0`. Dependencies/integration: architecture-level gating for ASI constants. Risks/study notes: tiny but ABI/ISA-version sensitive.
