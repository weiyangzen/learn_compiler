# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-405.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-405.xml`
XML source for the PowerPC 405 target description. It includes core/FPU and defines a `405` feature with explicit sparse regnums on anchors like `pvr`, `icdbdr`, `zpr`, and `ccr0`. Study note: unlike 403/603 family files, it does not include `power-oea.xml`, making the implemented SPR subset intentionally selective.
