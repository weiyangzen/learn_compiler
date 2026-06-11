# Research: sources/binutils-gdb/gas/testsuite/gas/i386/disp-imm-64.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/disp-imm-64.s`
Purpose: mixed 64-bit/32-bit operand-size test for large negative displacements and immediates in one file. It contrasts `%rax` and `%eax` address bases plus `%rcx`/`%ecx` immediates, so GAS must apply different range rules depending on operand width and addressing mode. Risk: accidental reuse of 32-bit truncation rules in 64-bit contexts.
