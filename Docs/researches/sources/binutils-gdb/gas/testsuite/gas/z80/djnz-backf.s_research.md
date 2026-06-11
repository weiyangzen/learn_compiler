# Research: sources/binutils-gdb/gas/testsuite/gas/z80/djnz-backf.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/z80/djnz-backf.s`
Purpose: backward-range `djnz` smoke/boundary test. Important symbols: global `label1`, `.space 126`, `djnz label1`. Dependencies/integration: checks relative branch displacement encoding near range limit. Risks/study: small but off-by-one relevant.
