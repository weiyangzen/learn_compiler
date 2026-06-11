# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-notrack.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-notrack.s`
Purpose: positive coverage for CET `notrack` prefix composition. Important items: `call/jmp` indirect through regs and memory, 32-bit-address forms, interaction with `bnd`, both prefix orders, Intel syntax mirror, and a few byte-level oddities at the end. Integration role: prefix-order parsing and legal target-form validation. Risks/study notes: good study file for how `notrack` composes with other control-flow prefixes.
