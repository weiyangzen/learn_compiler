# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-bad-1.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-bad-1.s`
Purpose: negative unwind-directive corpus covering misplaced `.handlerdata`, duplicate `.personality`/`.personalityindex`, personality with `.cantunwind`, missing `.endp`, and bad personality numbers. Integration role is unwind-directive state-machine validation. Risk is high sensitivity to directive ordering semantics.
