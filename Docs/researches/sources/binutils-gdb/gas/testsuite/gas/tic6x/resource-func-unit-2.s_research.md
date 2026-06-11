# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/resource-func-unit-2.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/resource-func-unit-2.s`
Purpose: same functional-unit conflict test as the previous file, but split across `.text.f1` and `.text.f2` sections and different units `.L1/.L2`. Integration role is resource tracking across section switches. Risk is stale packet context and cross-section unit accounting.
