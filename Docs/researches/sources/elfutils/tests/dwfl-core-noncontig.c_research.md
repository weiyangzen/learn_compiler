# Research: sources/elfutils/tests/dwfl-core-noncontig.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/dwfl-core-noncontig.c`
Purpose: validates `dwfl_core_file_report`/`dwfl_addrsegment` behavior for a core file containing non-contiguous mappings of the same shared object with another object in between. Important symbols: fixed address assertions for segment numbers 32, 33, 37, 40 and explanatory comment with mapping layout. Dependencies/integration: core-file ELF fixture passed as argv[1]. Study note: tests segment indexing, not symbolization.
