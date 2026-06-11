# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/ld_st_fsr.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/ld_st_fsr.s`
Purpose: positive test for `ld`/`st` with `%fsr`. Important symbols/config: `ld [%g3], %fsr` and `st %fsr, [%g3]`. Dependencies/integration: special treatment of FSR in generic load/store parser. Risks/study notes: simple but catches special-register routing mistakes.
