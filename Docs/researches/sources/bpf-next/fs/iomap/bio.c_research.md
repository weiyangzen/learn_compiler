# Research: sources/bpf-next/fs/iomap/bio.c

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/iomap/bio.c`
- Purpose: block-backed buffered read BIO assembly and completion handling for iomap.
- Important symbols: `iomap_bio_read_folio_range` appends folio ranges to a BIO or allocates a new one; `iomap_read_alloc_bio` sizes and initializes BIOs; `iomap_read_end_io` and `__iomap_read_end_io` complete folio reads; `iomap_fail_buffered_read` defers error completion to workqueue context; `iomap_bio_read_folio_range_sync` is the synchronous single-folio read helper.
- Dependencies: block BIO layer, integrity helpers (`fs_bio_integrity_*`), folio iteration, iomap iterators, and `iomap_finish_folio_read` from buffered-io code.
- Integration role: implements `iomap_bio_read_ops`, the standard read backend plugged into higher-level iomap buffered read paths.
- Risks: deferred error completion exists specifically to avoid nested lock/fserror issues; BIO sizing falls back to single-segment allocation on memory pressure; integrity verification is conditional and easy to miss when tracing read failures.
- Study notes: pair this with `buffered-io.c` to see the division of labor: buffered-io decides what to read, `bio.c` turns that into BIO submission/completion.
