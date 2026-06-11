# Research: sources/bpf-next/include/linux/iomap.h

Source group: `group-003766-daaee55975d3`
Grouped report: `Docs/researches/groups/group-003766-daaee55975d3_research.md`

## `sources/bpf-next/include/linux/iomap.h`
- Purpose: core filesystem iomap interface for extent mapping, buffered I/O, direct I/O, writeback, fiemap/seek, and folio-based read/write helpers.
- Important symbols/config: mapping types `IOMAP_HOLE`..`IOMAP_INLINE`; mapping flags `IOMAP_F_*`; operation flags `IOMAP_WRITE`, `IOMAP_DIRECT`, `IOMAP_DAX`, `IOMAP_ATOMIC`, etc.; `struct iomap`, `struct iomap_ops`, `struct iomap_iter`, `struct iomap_write_ops`, `struct iomap_read_ops`, `struct iomap_dio_ops`, `struct iomap_ioend`.
- Dependencies/integration/risks/study notes: integrates filesystems with block/DAX/writeback/direct-I/O engines. Many helpers encode nontrivial semantics: inclusive vs trimmed lengths, anonymous-write sectors, source-vs-destination maps for reflink/COW, and completion ordering via `iomap_ioend`. Risks come from flag combinations, stale cached maps, and the contract that successful submit/build paths must later call the corresponding finish/completion helpers.
