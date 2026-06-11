# Research: sources/bpf-next/block/ioctl.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/ioctl.c`
- Purpose: implements generic block-device ioctls, compat ioctls, persistent reservation ioctls, and io_uring discard command support.
- Important symbols: `blkdev_ioctl()`, `compat_blkdev_ioctl()`, `blkdev_common_ioctl()`, `blkpg_do_ioctl()`, discard/secure-erase/zeroout helpers, PR helpers (`blkdev_pr_*`), `blkdev_uring_cmd()`.
- ABI-relevant pieces: compat structs for `BLKPG` and `HDIO_GETGEO`; supported ioctl command set includes sizing, discard, zones, tracing, crypto, PR, read-only, and re-read-partition operations.
- Dependencies: capability checks, user-copy helpers, queue limits, partition management (`bdev_add/del/resize_partition()`), tracing, blk-crypto, metadata integrity, io_uring task-work completion.
- Integration role: common control plane for block devices, with fallback to driver-specific `fops->ioctl` / `compat_ioctl`.
- Risks/study notes: many operations require writable open mode plus non-readonly media; byte-range validation is strict and block-size aligned; `blkdev_flushbuf()` conditionally delegates to holder sync hooks; io_uring discard intentionally returns `-EAGAIN` for multi-bio NOWAIT cases.
