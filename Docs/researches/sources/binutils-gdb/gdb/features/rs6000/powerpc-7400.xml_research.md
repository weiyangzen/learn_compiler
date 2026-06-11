# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-7400.xml

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-7400.xml`
Declarative source for 7400/G4; it includes `power-core.xml`, `power-fpu.xml`, `power-oea.xml`, and `power-altivec.xml`. There is no local custom feature block beyond composition. Study note: the 7400 specialization is expressed entirely by including the AltiVec fragment, unlike 604/750/860 which add custom model-specific registers.
