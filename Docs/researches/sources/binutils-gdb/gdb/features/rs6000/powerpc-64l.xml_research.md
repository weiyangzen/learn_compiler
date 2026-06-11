# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-64l.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-64l.xml`
XML source for the Linux-flavored common64 target; it sets `powerpc:common64` and includes `power64-core.xml`, `power-fpu.xml`, and `power64-linux.xml`. Purpose is to add Linux special registers without changing the base ISA blocks. The main study point is composition order, because it drives generated reg numbering.
