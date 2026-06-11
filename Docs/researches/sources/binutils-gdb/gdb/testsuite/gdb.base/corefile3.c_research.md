# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/corefile3.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/corefile3.c`
Purpose: rich core-generator with file-backed, anonymous, and SysV shared memory mappings exposed as globals. Key symbols/config: globals `rw_mapping`, `malloc_buffer`, `anon_mapping`, `shm_mapping`, `mmapdata()`, `func1/func2`, optional `SA_FULLDUMP`. Dependencies/integration: `malloc`, file I/O, `mmap`, SysV SHM, `abort`. Risks/study notes: intentionally asserts mapping/data correctness before crashing; very Linux/Unix-core oriented.
