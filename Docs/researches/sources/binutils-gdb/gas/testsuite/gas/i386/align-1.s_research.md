# Research: sources/binutils-gdb/gas/testsuite/gas/i386/align-1.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-1.s`
Alignment-fill test using `.balign 8, 0x90` between ordinary instructions. This is about emitted padding bytes, not control flow; the main risk is wrong fill value or skipped alignment.
