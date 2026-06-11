# Research: sources/bpf-next/fs/iomap/iter.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/iter.c`
Purpose: generic iomap iteration driver that brackets filesystem `iomap_begin` / `iomap_end` callbacks and advances through a file range. Important symbols: `iomap_iter_reset_iomap()`, `iomap_iter_advance()`, `iomap_iter()`. Dependencies/integration: central control loop used by multiple iomap consumers; releases folio batches when `IOMAP_F_FOLIO_BATCH` was set and emits tracing on destination/source maps. Risks/study notes: loop termination hinges on `iter.status`, `iter.len`, advancement amount, and `IOMAP_F_STALE`; callers must follow the contract that leaving `iter.status` unchanged aborts the body after current mapping.
