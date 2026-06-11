# Research: sources/binutils-gdb/ld/testsuite/ld-auto-import/dll.c

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-auto-import/dll.c`
Purpose: DLL-side definitions for auto-import test data/functions. Integration: exports mutable globals and `func_ptr`; study note is that the client writes through multiple import paths, so this file supplies the authoritative storage.
