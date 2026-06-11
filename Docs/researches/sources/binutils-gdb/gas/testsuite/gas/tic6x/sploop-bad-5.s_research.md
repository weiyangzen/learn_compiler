# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/sploop-bad-5.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/sploop-bad-5.s`
Purpose: negative duplicate-mask test for `spmask/spmaskr`, including `||^` parallel packet variants. It ensures the same functional unit cannot be masked twice. Risk is deduplication across both inline lists and packet-carried mask context.
