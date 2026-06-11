# Research: sources/binutils-gdb/gas/testsuite/gas/i386/disp.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/disp.s`
Purpose: displacement/address expression test with large absolute constants, negative edge cases, segment overrides, and Intel `offset` syntax. It covers both memory and immediate interpretations for the same constants and distinguishes `%eax` versus `%ebx` destination widths. Integration role is parser and relocation classification; risk is ambiguity between absolute memory operands and immediates.
