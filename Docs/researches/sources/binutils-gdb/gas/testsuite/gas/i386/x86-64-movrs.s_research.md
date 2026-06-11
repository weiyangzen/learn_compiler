# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movrs.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movrs.s`
Purpose: positive coverage for scalar `movrs` and `prefetchrst2`. Important items: implicit-width `movrs` resolved by destination register size, edge displacements by width, Intel syntax memory types, and prefetch forms. Integration role: encoding and displacement-range checks for MOVRS family. Risks/study notes: shows one mnemonic dispatching to multiple widths based on destination type.
