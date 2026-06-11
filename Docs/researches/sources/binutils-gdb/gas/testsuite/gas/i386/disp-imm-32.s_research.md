# Research: sources/binutils-gdb/gas/testsuite/gas/i386/disp-imm-32.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/disp-imm-32.s`
Purpose: 32-bit analogue of the previous file. It probes large negative displacements around `0xffffffff` and oversized negatives like `-0x1ffffffff` in memory operands, EVEX memory operands, and immediates. Integration role is relocation/constant-range handling in 32-bit address and immediate contexts.
