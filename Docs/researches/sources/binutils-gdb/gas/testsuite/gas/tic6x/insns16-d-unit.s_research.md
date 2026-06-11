# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-d-unit.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/insns16-d-unit.s`
Purpose: raw compact-encoding corpus for C64x+ 16-bit D-unit formats, using `.short` sequences grouped by format labels like `dstk`, `dx2op`, `dx5`, `dx5p`, `dx1`, and `dpp`. `.align 16` and sentinel `.word 0xefe00000` blocks separate groups. Integration role is binary-tooling/disassembler verification more than parser testing; risks are exact opcode bitfields and packet-boundary alignment.
