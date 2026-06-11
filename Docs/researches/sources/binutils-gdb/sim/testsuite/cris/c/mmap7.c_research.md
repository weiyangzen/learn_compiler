# Research: sources/binutils-gdb/sim/testsuite/cris/c/mmap7.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/mmap7.c`
`mmap5.c` specialization that rounds both reservation and file mapping sizes up to the next 8 KiB boundary and uses `MAP_FIXED`. Purpose is to ensure file mappings larger than the underlying file still succeed when page-aligned; study note is explicit dependence on the CRIS 8 KiB-page model.
