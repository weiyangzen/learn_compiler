# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/parallel-bad-3.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/parallel-bad-3.s`
Purpose: negative test for execute packets that exceed the maximum number of parallel instructions. It opens a packet and adds eight continuations. Integration role is resource-limit checking; risk is off-by-one packet-size enforcement.
