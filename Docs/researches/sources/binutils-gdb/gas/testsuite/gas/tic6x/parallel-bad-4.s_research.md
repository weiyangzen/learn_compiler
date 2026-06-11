# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/parallel-bad-4.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/parallel-bad-4.s`
Purpose: same overfull execute-packet test as `parallel-bad-3.s` but with section switching between `f1` and `f2`. Integration role is packet-length enforcement when packet state spans sections. Risk is that section transitions may accidentally reset or duplicate packet counters.
