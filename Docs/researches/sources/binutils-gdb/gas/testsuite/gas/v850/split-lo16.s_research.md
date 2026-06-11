# Research: sources/binutils-gdb/gas/testsuite/gas/v850/split-lo16.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/v850/split-lo16.s`
Purpose: regression coverage for low-16 splitting across arithmetic and memory forms. Important symbols: `hi(foo)`, `lo(foo)`, numeric `lo(...)` expressions, and PR 28292 case `st.b r10, VSWC[r0]`. Dependencies/integration: stresses relocation splitting and constant truncation in loads/stores/adds. Risks/study: mixes symbolic and literal low-half cases; especially relevant for fixup generation correctness.
