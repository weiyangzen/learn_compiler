# Research: sources/bpf-next/arch/sh/lib/io.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/io.c`
- Purpose: concrete SH implementations of longword raw I/O string helpers.
- Important symbols: `__raw_readsl()` aligns destination then performs an unrolled 32-byte read burst; `__raw_writesl()` streams longword writes in a tight loop.
- Dependencies/integration: exports symbols for generic I/O APIs/macros from `linux/io.h`.
- Risks/study notes: assembly assumes repeated reads from one MMIO address; destination alignment affects fast-path entry.
