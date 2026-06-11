# Research: sources/bpf-next/fs/iomap/direct-io.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/iomap/direct-io.c`
Purpose: core iomap direct-I/O engine for reads and writes, including sync/async completion, NOWAIT/partial retry behavior, cache invalidation, integrity, fscrypt, and block-layer submission. Important symbols: private `IOMAP_DIO_*` flags, `struct iomap_dio`, `iomap_dio_complete()`, `__iomap_dio_rw()`, `iomap_dio_bio_end_io()`, and per-extent helpers `iomap_dio_bio_iter()`, `iomap_dio_inline_iter()`, `iomap_dio_hole_iter()`. Dependencies/integration: drives `iomap_iter()` with filesystem-provided `iomap_ops` and optional `iomap_dio_ops`; interacts with bios, ioend completion, fscrypt, integrity payloads, `inode_dio_begin/end`, page invalidation, `generic_write_sync`, and superblock `s_dio_done_wq`. Risks/study notes: highly concurrency-sensitive refcount/error/wakeup flow; correctness depends on when completion is punted to workqueues, on short-I/O/tail-zeroing rules for unwritten/new/extending writes, and on fallback signaling via `-ENOTBLK` / `-EAGAIN`.
