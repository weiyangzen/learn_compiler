# Research: sources/binutils-gdb/gas/testsuite/gas/i386/movrs.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/movrs.s`
Purpose: positive 32-bit `prefetchrst2` coverage, despite the filename hinting at MOVRS family. Important symbols/config: `_start`, `_intel`, large positive and negative displacements; integration role: validates a specific memory-only hint instruction in both syntaxes; risks/study notes: filename is broader than visible contents, so don’t assume unseen MOVRS mnemonics are part of this file.
