# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/parallel-bad-2.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/parallel-bad-2.s`
Purpose: negative test for illegal positions of `||`, such as beginning a function or following a data directive/label where no execute packet is open. It isolates state-machine validation rather than opcode semantics. Risk is packet-state bookkeeping across non-instruction lines.
