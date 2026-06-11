# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/coremaker2.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/coremaker2.c`
Purpose: tests reading core memory across intentionally overlaid one-page holes in both writable and read-only large buffers. Key symbols/config: globals `pagesize`, `addr`, `mbuf_ro`, `mbuf_rw`, 256 KiB `buf_rw`, compile-time initialized 256 KiB `buf_ro`, two fixed `mmap` overlays, final `abort()`. Dependencies/integration: page-size queries, `MAP_FIXED`, corefile memory reconstruction from executable versus core. Risks/study notes: correctness depends on page alignment/address computation and OS honoring fixed anonymous mappings.
