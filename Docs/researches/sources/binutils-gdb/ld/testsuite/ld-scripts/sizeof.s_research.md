# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/sizeof.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/sizeof.s`
Purpose: local symbol `local_sym` followed by 16 bytes of space. Integration role: used in script tests involving `SIZEOF` or section-relative symbol calculations. Risk: symbol is local, so exported-symbol assumptions would be wrong.
