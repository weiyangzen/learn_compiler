# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-2.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools-2.s`
Purpose: tests automatic literal pool placement over a long distance. Important symbols: global `_start`, forward jump `j 1f`, `.rep 33000` of `movi a2, 0xf03df03d`, label `1`, `ret`. Dependencies/integration: stresses Xtensa literal-pool insertion/relaxation when many literal-requiring instructions appear before control rejoins. Risks/study: range and pool-placement behavior are the core concern.
