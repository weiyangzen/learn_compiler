# Research: sources/bpf-next/fs/direct-io.c

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/direct-io.c`
- Purpose: generic block-device backed O_DIRECT engine for filesystems using `get_block_t`, handling block mapping, page extraction/pinning, BIO assembly/submission, completion, and optional async completion deferral.
- Important symbols/configuration: `struct dio_submit` tracks submission-side mapping/BIO assembly state; `struct dio` tracks shared completion state; `DIO_PAGES` batch size for `iov_iter_extract_pages`; flags `DIO_COMPLETE_ASYNC`/`DIO_COMPLETE_INVALIDATE`; exported entrypoint `__blockdev_direct_IO()`.
- Dependencies: block layer (`bio`, `submit_bio`, blk plugs), inode direct-I/O accounting (`inode_dio_begin/end`), `iov_iter_extract_pages`, buffer_heads and filesystem `get_block`, writeback invalidation helpers, workqueues for deferred completion.
- Integration role: common helper used by filesystems that want old-style `get_block`-based direct I/O instead of iomap. It bridges VFS kiocb/iov_iter semantics to BIOs and completion callbacks (`dio_iodone_t`).
- Risks: alignment handling via `blkfactor` and sub-block zeroing is complex; hole handling returns `-ENOTBLK` on writes to force buffered fallback; async completion/refcounting is delicate; page pinning/unpinning paths differ for pinned vs non-pinned extraction; `end_io` callback ordering matters for extent conversion before cache invalidation.
- Study notes: read top-down from `__blockdev_direct_IO()` into `do_direct_IO()`; understand three phases: page extraction, block mapping, BIO submission; then trace completion via `dio_bio_end_*`, `dio_await_completion()`, `dio_complete()`.
