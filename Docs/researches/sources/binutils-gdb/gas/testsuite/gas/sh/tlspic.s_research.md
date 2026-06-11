# Research: sources/binutils-gdb/gas/testsuite/gas/sh/tlspic.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/tlspic.s`
Purpose: SH main-binary PIC TLS test. Important symbols/config: function `fn`, GOT setup via `.L3`, `foo@GOTTPOFF`, and `stc gbr,r1`. Dependencies/integration: covers PIC local-exec/initial-exec style access using GOT-resolved TLS offsets. Risks/study notes: pairs with `tlsnopic.s` and `tlsd.s` to separate TLS model handling.
