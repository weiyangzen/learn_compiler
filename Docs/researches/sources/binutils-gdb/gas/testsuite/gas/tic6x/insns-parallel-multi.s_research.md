# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-parallel-multi.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns-parallel-multi.s`
Purpose: tests execute-packet continuation across `.section` switches using multiple text subsections `f1` and `f2`. Important configuration is `.nocmp` plus repeated `|| nop` lines resumed after section changes. Integration role is packet-state persistence across section transitions; risk is stale packet context leaking or being cleared incorrectly.
