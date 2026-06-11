# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mapsecs.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapsecs.s`
Purpose: mapping-symbol correctness in multiple `.text.*` sections with code/data interleaving. Important symbols/config: functions `f1`/`f2`, inner labels, `.word 1` inside text. Dependencies: section-scoped mapping-symbol emission. Integration role: tests mapping boundaries in split text sections. Risks/study: data in function section is deliberate.
