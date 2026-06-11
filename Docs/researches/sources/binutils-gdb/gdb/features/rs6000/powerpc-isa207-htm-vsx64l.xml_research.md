# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx64l.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx64l.xml`
XML source for the PPC64 HTM-rich layout; it layers the same feature families as the 32-bit file but swaps in `power64-core.xml`, `power64-linux.xml`, and `power64-htm-core.xml`. Purpose is feature composition with the correct 64-bit core/checkpointed-core fragment. Study note: the dedicated `power64-htm-core.xml` include explains the width differences seen in the generated `.c`.
