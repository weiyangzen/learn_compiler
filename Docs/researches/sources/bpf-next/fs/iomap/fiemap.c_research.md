# Research: sources/bpf-next/fs/iomap/fiemap.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/fiemap.c`
Purpose: adapts iomap extents to FIEMAP and legacy `bmap` queries. Important symbols: `iomap_to_fiemap()`, `iomap_fiemap_iter()`, `iomap_fiemap()`, `iomap_bmap()`. Dependencies/integration: consumes `iomap_iter()` mappings with `IOMAP_REPORT`; maps iomap types/flags to `FIEMAP_EXTENT_*`, and uses `filemap_write_and_wait()` before legacy block mapping. Risks/study notes: hole handling is intentionally skipped until the previous non-hole extent is emitted; `IOMAP_NULL_ADDR` is converted to zero physical address; `iomap_bmap()` aborts by leaving `iter.status` unset, so iterator semantics matter.
