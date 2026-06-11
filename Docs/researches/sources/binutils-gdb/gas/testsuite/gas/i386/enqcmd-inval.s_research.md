# Research: sources/binutils-gdb/gas/testsuite/gas/i386/enqcmd-inval.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/enqcmd-inval.s`
Purpose: negative test for invalid `ENQCMD[S]` operand-size combinations in 32-bit mode. It mixes `%si` with `%eax` and `%esi` with `%ax` in both syntaxes to ensure mismatched register/address sizes are rejected. Integration role is operand validation.
