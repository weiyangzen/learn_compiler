# Research: sources/bpf-next/block/fops.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/fops.c`
- Purpose: implements core `struct file_operations` and `address_space_operations` for block special files via `def_blk_fops` and `def_blk_aops`.
- Important symbols: `blkdev_direct_IO()` chooses between `__blkdev_direct_IO_simple()`, `__blkdev_direct_IO_async()`, and multi-bio `__blkdev_direct_IO()`; `blkdev_open()`, `blkdev_read_iter()`, `blkdev_write_iter()`, `blkdev_fallocate()`, `blkdev_fsync()`, `blkdev_mmap_prepare()`, `file_to_blk_mode()`.
- Configuration split: `CONFIG_BUFFER_HEAD` selects legacy buffer-head read/writeback helpers; otherwise iomap-backed folio read/readahead/writeback is used through `blkdev_iomap_ops`.
- Dependencies: deep coupling to BIO/block layer (`bio_alloc_bioset`, `submit_bio*`, integrity metadata, write streams, `blkdev_issue_flush`, `blkdev_issue_zeroout`), inode/page-cache invalidation helpers, and io_uring command path (`blkdev_uring_cmd`).
- Integration role: this is the VFS-facing entry point for raw block device I/O, bridging buffered I/O, direct I/O, page-cache invalidation, metadata integrity, atomic write capability, and partition-size bounds.
- Risks/study notes: alignment checks are strict (`blkdev_dio_invalid()`); async DIO overloads `iocb->private`; NOWAIT multi-bio DIO deliberately falls back with `-EAGAIN`; write paths carefully truncate/reexpand iterators; atomic writes reject several mixed cases.
