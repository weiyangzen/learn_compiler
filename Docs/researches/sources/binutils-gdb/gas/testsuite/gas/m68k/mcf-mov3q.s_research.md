# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-mov3q.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/mcf-mov3q.s`
Smoke test for ColdFire `mov3q.l`, covering immediate values `-1..7` into every major destination addressing mode: data register, address register, indirect, postincrement, predecrement, displacement, indexed, absolute short, and absolute long. Important symbols are just `test_mov3q`; the file depends on the assembler recognizing the ColdFire-only opcode and mode legality. Integration role is mode coverage for one instruction family; study note: the inline “Mode N” comments map each line to the backend’s addressing-mode tables.
