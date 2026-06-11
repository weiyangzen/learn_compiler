# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-64.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-64.xml`
Minimal declarative source for the common 64-bit UISA view; it sets `<architecture>powerpc:common64</architecture>` and includes `power64-core.xml` plus `power-fpu.xml`. Purpose is composition, not custom logic. Study note: this is the clean baseline from which Linux/vector/VSX variants are extended.
