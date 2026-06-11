# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/coremaker.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/coremaker.c`
Purpose: classic core dump generator with globals spanning data, bss, read-only data, heap, RW/RO file mappings, and anonymous mapping. Key symbols/config: `buf1/buf2/buf2ro/buf3`, `coremaker_data`, `coremaker_bss`, `coremaker_ro`, `mmapdata()`, optional `sleep` mode in `main`. Dependencies/integration: file I/O, `mmap`, `abort`, possible AIX `SA_FULLDUMP`. Risks/study notes: error handling uses sentinel `(char *)-1` for some mappings because tests inspect that; long-lived fixture for many corefile/debug-data checks.
