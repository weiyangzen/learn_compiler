# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-s-unit.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-s-unit.s`
Purpose: raw compact S-unit encoding suite covering non-saturating and saturating forms, immediate forms, shifts, extracts, constant moves, and crosspath variants via grouped `.short` patterns. Labels such as `s3_nosat_op_0`, `smvk8`, `ssh5_sat`, `s2ext`, `sx1b_rs` expose format families. Integration role is compact-instruction decoder coverage; risks are saturation bits, register-source variants, and RS modifier encoding.
