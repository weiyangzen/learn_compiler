# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-s-unit-pcrel.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-s-unit-pcrel.s`
Purpose: raw compact S-unit PC-relative encoding corpus with groups `sbs7`, `sbu8`, `scs10`, `sbs7c`, and `sbu8c`. The sentinel word includes `| 0x8000`, likely toggling PC-relative format bits. Integration role is compact branch/call decoder verification; risk is signed/unsigned displacement-field interpretation.
