# Research: sources/binutils-gdb/gas/testsuite/gas/i386/padlock-bad.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/padlock-bad.s`
Purpose: negative/edge prefix-use test for VIA PadLock instructions with `rep`, `repe`, `repne`, and `data16`. Important symbols/config: label `foo`, `xstore`, `xsha1`; integration role: validates prefix legality or special handling on vendor-specific opcodes; risks/study notes: compare with positive PadLock files.
