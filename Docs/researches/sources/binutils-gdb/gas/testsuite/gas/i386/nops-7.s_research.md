# Research: sources/binutils-gdb/gas/testsuite/gas/i386/nops-7.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/nops-7.s`
Purpose: multiple large `.p2align` boundaries in one file to observe padding sizes from 2^9 down to 2^5. Important symbols/config: `_start`, `func1`..`func5`; integration role: padding-generation regression at function-like boundaries; risks/study notes: labels make the generated holes easy to inspect in objdump.
