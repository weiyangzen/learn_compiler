# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-32l.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-32l.xml`
XML source for 32-bit Linux ISA 2.05; it composes `power-core.xml`, `power-fpu-isa205.xml`, and `power-linux.xml` under `powerpc:common`. The notable configuration is the switch from classic `power-fpu.xml` to ISA-2.05 FPU definitions. Study note: the include choice, not local XML content, drives the changed `fpscr` model.
