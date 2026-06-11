# Research: sources/bpf-next/fs/iomap/buffered-io.c

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/iomap/buffered-io.c`
- Purpose: iomap’s buffered I/O engine for folio reads, buffered writes, zeroing, page_mkwrite, delalloc cleanup, dirty-range tracking, and writeback.
- Important symbols: `struct iomap_folio_state` tracks per-block uptodate/dirty bits plus pending read/write byte counts; `iomap_read_folio` / `iomap_readahead` drive read iteration; `iomap_file_buffered_write` and `iomap_write_iter` implement buffered writes; `iomap_zero_range`, `iomap_truncate_page`, `iomap_file_unshare` cover range mutation paths; `iomap_writeback_folio` and `iomap_writepages` implement buffered writeback.
- Dependencies: iomap iteration APIs, folio/pagecache helpers, buffer-head fallback paths, readahead/writeback infrastructure, fserror reporting, and local `bio.c` synchronous/asynchronous read helpers.
- Integration role: this is the main reusable buffered-I/O backend for iomap filesystems, abstracting filesystem-specific mapping decisions behind `iomap_ops` and optional `iomap_write_ops`.
- Risks: correctness depends on subtle `iomap_folio_state` accounting so concurrent partial reads/writes do not clobber uptodate state; short writes can force retries and delalloc cleanup; stale iomaps must be detected before acting on locked folios; EOF and sub-folio block-size behavior are explicitly special-cased.
- Study notes: read in phases: per-folio state management, read path, write path, then writeback/delalloc release. The comments around `read_bytes_pending`, `write_bytes_pending`, and `iomap_write_delalloc_release` explain the hardest invariants.
