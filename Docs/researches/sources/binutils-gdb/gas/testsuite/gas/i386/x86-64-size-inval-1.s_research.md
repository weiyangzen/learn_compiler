# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-size-inval-1.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-size-inval-1.s`
Purpose: negative `@SIZE` overflow tests for 32-bit relocations. Important items: `.comm` sizes near `2^32`, `movl $xxx@SIZE + 100`, and `.long` emissions. Integration role: relocation overflow diagnostics. Risks/study notes: boundary arithmetic is the whole test.
