# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32l.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32l.xml`
XML source for common 32-bit Linux plus AltiVec; includes `power-core.xml`, `power-fpu.xml`, `power-linux.xml`, and `power-altivec.xml`. Its value is in composition order: Linux precedes AltiVec and therefore changes numbering in generated output. Study note: compare directly with `powerpc-altivec32.xml` to see how small XML changes affect the ABI-facing register map.
