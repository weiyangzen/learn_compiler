# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/subalign.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/subalign.s`
Purpose: creates three custom writable sections each with an 8-byte alignment and 1-byte payload. Integration role: feeds linker-script `SUBALIGN` tests where output alignment overrides input section alignment. Risk: the section-local alignments are the point.
