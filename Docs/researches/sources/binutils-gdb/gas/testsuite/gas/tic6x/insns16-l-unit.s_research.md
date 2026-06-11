# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-l-unit.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-l-unit.s`
Purpose: raw compact C64x+ L-unit encoding suite, grouped by operation classes such as `l3_nosat_l`, `l3_sat_h`, `l3i`, `l2c_op_*`, `lx5`, `lx3c`, `lx1c`, and `lx1`. Sentinel words split groups and sometimes encode mode bits. Integration role is binary encoding/disassembly coverage; risks are saturation-bit interpretation and operation-subfield decoding.
