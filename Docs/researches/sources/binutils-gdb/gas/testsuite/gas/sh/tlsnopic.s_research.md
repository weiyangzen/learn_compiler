# Research: sources/binutils-gdb/gas/testsuite/gas/sh/tlsnopic.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/tlsnopic.s`
Purpose: SH local-exec/non-PIC TLS test. Important symbols/config: `.tdata`, function `fn`, `stc gbr,r1`, and `foo@TPOFF`. Dependencies/integration: validates TLS offset relocation emission without PIC/GOT scaffolding. Risks/study notes: simple but ABI-relevant; `gbr` usage is the key SH TLS mechanism here.
