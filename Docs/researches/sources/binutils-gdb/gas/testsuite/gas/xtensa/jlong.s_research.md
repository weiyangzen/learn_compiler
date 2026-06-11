# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/jlong.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/jlong.s`
Purpose: tests long-jump syntax `j.l` across sections. Important symbols: `.text.1`, `.text.2`, `.Lfar`, `.Lnear`, registers `a8/a9`. Dependencies/integration: validates explicit long-jump encoding and cross-section relocation behavior. Risks/study: useful for comparing automatic longcall relaxation vs explicit long form.
