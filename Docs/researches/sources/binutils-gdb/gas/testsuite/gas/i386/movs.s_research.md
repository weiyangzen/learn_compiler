# Research: sources/binutils-gdb/gas/testsuite/gas/i386/movs.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/movs.s`
Purpose: positive movs-sign-extension alias coverage (`movsb*`, `movsw*`, `movsl*`) across destination widths and optional x86_64 cases. Important symbols/config: label `movs`, `.ifdef x86_64`; integration role: validates alias mnemonics that overlap with string-op names; risks/study notes: this file is about extension mnemonics, not `movs` string instructions.
