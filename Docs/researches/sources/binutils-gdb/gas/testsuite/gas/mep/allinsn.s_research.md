# Research: sources/binutils-gdb/gas/testsuite/gas/mep/allinsn.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mep/allinsn.s`
Massive MeP opcode and relocation corpus: it defines many global labels, then exercises core integer ops, loads/stores, branches, control-register transfers, coprocessor instructions, saturating ops, special reloc modifiers (`%lo`, `%hi`, `%uhi`, `%sdaoff`, `%tpoff`), and encoding-boundary cases near the end. Integration role is end-to-end coverage of MeP syntax, encoding, and relocation lowering. Main risk is diagnostic localization because the file is enormous, but as study material it exposes the backend’s accepted instruction families and immediate/addressing boundaries in one place.
