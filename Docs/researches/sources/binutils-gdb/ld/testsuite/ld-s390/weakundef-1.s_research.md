# Research: sources/binutils-gdb/ld/testsuite/ld-s390/weakundef-1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/weakundef-1.s`
Purpose: s390 weak-undefined symbol test using a wide set of relocation-bearing instructions against `wu` and `wd`. Important symbols: strong data `d`, weak defined `wd`, weak undefined `wu`, and references through `larl`, `brasl`, `crl`, `lrl`, `strl`, `exrl`, `pfdrl`. Integration role: ensures weak undefined handling is consistent across many relocation types, not just calls. Risk: this is a good survey file for which relocations are permitted to target weak undefineds.
