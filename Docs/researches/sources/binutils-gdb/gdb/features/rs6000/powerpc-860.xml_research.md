# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-860.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-860.xml`
XML source for 860/850; it includes core/FPU/OEA and declares a large custom `860` feature block with 47 32-bit registers. Purpose is to encode the embedded-specific extension plainly for code generation. Study note: unlike modern composed XMLs, nearly all specialization here is manual register enumeration.
