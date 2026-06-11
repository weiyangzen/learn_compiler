# Research: sources/binutils-gdb/ld/testsuite/ld-s390/gotreloc-1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/gotreloc-1.s`
Purpose: matrix of s390 GOT relocation forms across 64-bit (`lgrl`, `lg`) and 31-bit-width instructions (`lrl`, `l`, `ly`), plus `_GLOBAL_OFFSET_TABLE_@GOTENT` and a misaligned symbol case. Important symbols are `bar` and `misaligned_sym` in `.data`. Integration role: verifies relocation acceptance and alignment diagnostics/behavior for GOT references. Risk: `misaligned_sym` is intentionally awkward and likely targets edge-case linker checks.
