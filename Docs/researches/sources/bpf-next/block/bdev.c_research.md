# Research: sources/bpf-next/block/bdev.c

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/block/bdev.c`
Implementation of block-device object lifecycle, open/close/claim semantics, cache invalidation, blocksize negotiation, freeze/thaw hooks, and the pseudo-filesystem that backs block device inodes.

Important symbols:
- Object/container helpers: `struct bdev_inode`, `BDEV_I()`, `BD_INODE()`, `I_BDEV()`, `file_bdev()`.
- Cache/page management: `kill_bdev()`, `invalidate_bdev()`, `truncate_bdev_range()`, `sync_blockdev*()`.
- Blocksize handling: `set_init_blocksize()`, `bdev_validate_blocksize()`, `set_blocksize()`, `sb_set_blocksize()`, `sb_min_blocksize()`.
- Freeze/thaw: `bdev_freeze()`, `bdev_thaw()`.
- Pseudo-fs lifecycle: `bdev_alloc_inode()`, `bdev_free_inode()`, `bdev_cache_init()`, `bdev_alloc()`, `bdev_add()`, `bdev_drop()`.
- Open/claim path: `bd_prepare_to_claim()`, `bd_abort_claiming()`, `bdev_open()`, `bdev_release()`, `bdev_fput()`, `blkdev_get_no_open()`, `bdev_file_open_by_dev()`, `bdev_file_open_by_path()`.
- Misc exported helpers: `lookup_bdev()`, `bdev_mark_dead()`, `sync_bdevs()`, `bdev_statx()`, `disk_live()`, `block_size()`.

Dependencies/integration:
- Central integration point between VFS (`inode`, `file`, pseudo fs), gendisk/driver `fops`, device cgroups, security hooks, page cache, and event polling.
- `block/Kconfig` affects behavior through `CONFIG_BLK_DEV_WRITE_MOUNTED` and legacy autoload support.
- Uses disk holder operations (`freeze`, `thaw`, `mark_dead`) when provided; otherwise falls back to generic sync behavior.

Risks:
- Claiming/open flow is concurrency-sensitive: `bdev_lock`, per-disk `open_mutex`, `bd_holder_lock`, and wait-on-`bd_claiming` must stay ordered correctly.
- Write restriction logic (`bd_writers`, `BLK_OPEN_RESTRICT_WRITES`, boot param `bdev_allow_write_mounted`) is easy to misuse and has direct filesystem-safety implications.
- `set_blocksize()` has a subtle folio-size invalidation sequence; comments explain a real crash hazard if ordering is wrong.

Study notes:
- The pseudo-fs exists so block devices have inodes/mappings independent of device-node dentries.
- Exclusive opens are holder-based and nest for the same holder.
- `bdev_release()` may sync before taking `open_mutex` as an optimization for likely-last-closer behavior.
