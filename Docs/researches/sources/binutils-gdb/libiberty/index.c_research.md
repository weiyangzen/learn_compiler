# Research: sources/binutils-gdb/libiberty/index.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/index.c`
- Purpose: obsolete compatibility stub for `index`.
- Important symbols/configuration: `index` forwards directly to `strchr`.
- Dependencies/integration: no libiberty internals; just fills a libc gap.
- Risks/study notes: minimal risk, but this exists solely for old source compatibility.
