# Research: sources/binutils-gdb/gas/testsuite/gas/i386/nops-2.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/nops-2.s`
Purpose: variant of `nops-1.s` with an initial non-`clc` instruction before alignment tests. Important symbols/config: label `nop` then `nop15`..`nop2`; integration role: checks whether previous instruction type influences alignment filler choice; risks/study notes: compare with `nops-1.s`.
