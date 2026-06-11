# Research: sources/bpf-next/fs/iomap/internal.h

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/internal.h`
Purpose: small internal header for iomap-only helpers and declarations. Important symbols: `IOEND_BATCH_SIZE`, `iomap_max_bio_size()`, `iomap_finish_ioend_buffered_read()`, `iomap_finish_ioend_direct()`, `iomap_bio_read_folio_range_sync()`. Dependencies/integration: ties buffered/direct ioend completion paths together and conditions synchronous folio-range reads on `CONFIG_BLOCK`. Risks/study notes: integrity-enabled I/O reduces max bio size via block limits; the non-`CONFIG_BLOCK` stub hard-fails with `WARN_ON_ONCE`, so callers assume block support in practice.
