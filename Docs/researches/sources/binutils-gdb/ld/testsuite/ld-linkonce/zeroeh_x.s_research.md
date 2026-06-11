# Research: sources/binutils-gdb/ld/testsuite/ld-linkonce/zeroeh_x.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/zeroeh_x.s`
Purpose: main object references linkonce functions `fn`/`fn2`, defines one linkonce function `fn`, and supplies EH tables/FDEs tied to it. It tests that when duplicate linkonce functions are discarded, associated EH data remains coherent.
