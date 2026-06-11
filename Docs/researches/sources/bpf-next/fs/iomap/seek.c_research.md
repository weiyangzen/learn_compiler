# Research: sources/bpf-next/fs/iomap/seek.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/seek.c`
Purpose: implements SEEK_HOLE / SEEK_DATA on top of iomap mappings plus page-cache checks inside unwritten extents. Important symbols: `iomap_seek_hole_iter()`, `iomap_seek_hole()`, `iomap_seek_data_iter()`, `iomap_seek_data()`. Dependencies/integration: uses `iomap_iter()` with `IOMAP_REPORT` and `mapping_seek_hole_data()` to refine answers for unwritten extents. Risks/study notes: unwritten extents are treated specially because logical allocation does not always mean user-visible data; return conventions differ at EOF (`size` for hole, `-ENXIO` for data).
