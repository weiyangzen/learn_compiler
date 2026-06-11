## `sources/bpf-next/fs/btrfs/volumes.h`
- Purpose: core Btrfs device/chunk mapping header. It defines raid/profile constants, device and filesystem-device state, logical-to-physical mapping structures, and the public entry points for chunk/device management.
- Important symbols: `BTRFS_STRIPE_LEN` and related shift/mask helpers; `enum btrfs_raid_types` plus compile-time sanity checks tying on-disk profile bits to in-memory indices; `struct btrfs_device`, `struct btrfs_fs_devices`, `struct btrfs_io_context`, `struct btrfs_chunk_map`, `struct btrfs_raid_attr`, `struct btrfs_balance_control`, `struct btrfs_dev_lookup_args`.
- Concurrency/configuration: 32-bit SMP/PREEMPTION builds get special `BTRFS_DEVICE_GETSET_FUNCS()` wrappers using seqcount or preemption disable to read/write 64-bit device counters safely; device stats updates use atomic ops plus memory-order comments.
- Dependencies: Linux block layer, list/rbtree/kobject/completion/refcount primitives, Btrfs UAPI structs/flags, and internal headers such as `extent-io-tree.h` and `fs.h`.
- Integration role: this is the shared contract for implementations in the volume/chunk/zoned/device-replace paths. Callers use it to map bios, manage devices, inspect RAID layout, update per-profile availability, and handle zoned/multi-device bookkeeping.
- Risks/study notes: many fields are lock-context sensitive (`device_list_mutex`, `chunk_mutex`, `uuid_mutex`, per-profile spinlock); several state bits encode subtle lifecycle states; `btrfs_io_context`’s replace/full-stripe semantics are easy to misuse; RAID index/profile mapping is tightly coupled to on-disk flag layout.

## `sources/bpf-next/fs/btrfs/xattr.c`
- Purpose: implementation of Btrfs extended attributes: get, set/remove, list, VFS handler glue, property xattrs, and security-xattr initialization for new inodes.
- Important symbols: `btrfs_getxattr()`, `btrfs_setxattr()`, `btrfs_setxattr_trans()`, `btrfs_listxattr()`, the four `xattr_handler` instances, `btrfs_initxattrs()`, and `btrfs_xattr_security_init()`.
- Data layout details: xattrs are packed as `| btrfs_dir_item | name | data |` inside a leaf item. Reads compute the data pointer manually; updates may extend/truncate an existing leaf item or delete/reinsert one packed entry among several.
- Dependencies: VFS/xattr/security APIs, POSIX ACL/security prefixes, Btrfs tree/path/dir-item helpers, transaction handling, inode update helpers, and property validation (`btrfs_validate_prop`, `btrfs_set_prop`).
- Integration role: bridges VFS xattr operations to Btrfs dir-item storage and ensures inode metadata (`iversion`, ctime, inode item update) is updated transactionally after xattr changes.
- Risks: correctness depends on atomic replace behavior so readers never observe a missing ACL/xattr during overwrite; `-EOVERFLOW`/`-EEXIST` paths depend on matching packed dir items correctly; `current->journal_info` reuse is special-cased for security xattrs during inode creation; capability-xattr absence is cached in `BTRFS_INODE_NO_CAP_XATTR`, so flag maintenance must stay consistent.

## `sources/bpf-next/fs/btrfs/xattr.h`
- Purpose: public xattr API for the Btrfs subtree.
- Important symbols: exported `btrfs_xattr_handlers[]` and prototypes for `btrfs_getxattr`, `btrfs_setxattr`, `btrfs_setxattr_trans`, `btrfs_listxattr`, and `btrfs_xattr_security_init`.
- Dependencies: only basic kernel types plus forward declarations for VFS objects and `btrfs_trans_handle`.
- Integration role: keeps xattr users decoupled from `xattr.c` internals while exposing the handler table used by inode/superblock setup.
- Risks/study notes: small header, but its signatures define the transaction boundary split between raw `btrfs_setxattr()` and transaction-managing `btrfs_setxattr_trans()`.

## `sources/bpf-next/fs/btrfs/zlib.c`
- Purpose: zlib compression backend for Btrfs, including workspace allocation and bio/folio-based compression and decompression paths.
- Important symbols: `struct workspace`, `zlib_get_workspace()`, `zlib_alloc_workspace()`, `zlib_compress_bio()`, `zlib_decompress_bio()`, `zlib_decompress()`, and `btrfs_zlib_compress`.
- Configuration/hardware path: `need_special_buffer()` and `copy_data_into_buffer()` add an s390-specific path for DFLTCC hardware acceleration, requiring a larger temporary input buffer than a single folio/page.
- Dependencies: Linux zlib APIs, folio/bio helpers, Btrfs compression helpers (`btrfs_compress_filemap_get_folio`, `btrfs_alloc_compr_folio`, `btrfs_decompress_buf2page`), and filesystem geometry from `fs_info`.
- Integration role: provides one selectable compression implementation behind the common Btrfs compression workspace interface.
- Risks: many cleanup edges around mapped folios and output folios; the compressor aborts with `-E2BIG` on expansion heuristics and output-overrun checks; `zlib_decompress()` assumes single-sector bounded input/output; header parsing in decompression skips the zlib wrapper when the stream looks like raw deflate without preset dictionary.

## `sources/bpf-next/fs/btrfs/zoned.c`
- Purpose: main zoned-block-device implementation for Btrfs. It discovers device zone geometry, validates zoned mode, manages superblock log zones, tracks active zones, reconstructs block-group write pointers, enforces sequential-write rules, and reclaims/resets zones.
- Important symbols: zone discovery and validation (`btrfs_get_dev_zone_info[_all_devices]`, `btrfs_check_zoned_mode`, `btrfs_check_mountopts_zoned`); superblock-log handling (`btrfs_sb_log_location[_bdev]`, `btrfs_advance_sb_log`, `btrfs_reset_sb_log_zones`); block-group loading/activation/finish (`btrfs_load_block_group_zone_info`, `btrfs_zone_activate`, `btrfs_zone_finish`, `btrfs_zone_finish_one_bg`); ordered-write fixups (`btrfs_finish_ordered_zoned`, `btrfs_record_physical_zoned`); reclaim/reset helpers (`btrfs_reset_unused_block_groups`, `btrfs_zoned_should_reclaim`).
- RAID/profile handling: `btrfs_load_block_group_by_raid_type()` dispatches to separate recovery logic for single, DUP, RAID1/1C3/1C4, RAID0, and RAID10. RAID56 is explicitly unsupported here. Mixed conventional/sequential zones are handled by synthesizing allocation offsets from existing extents plus zone write pointers.
- Dependencies: block zoned APIs (`blkdev_report_zones_cached`, `blkdev_zone_mgmt`, `bdev_*_zones`), Btrfs mapping/device/block-group/dev-replace/transaction/sysfs layers, and filesystem-wide locks/lists/flags.
- Integration role: this file is the policy engine that makes zoned devices usable across mount, allocation, writeback, relocation, superblock IO, and background reclaim. It also exports test-visible logic for RAID-type block-group loading.
- Risks: concurrency and lock ordering are central; comments call out deadlock-sensitive paths involving extent-buffer locks, `chunk_mutex`, zoned metadata IO lock, and dev-replace `rwsem`. Error handling distinguishes corruption (`-EUCLEAN`), impossible geometry/state (`-EINVAL`), and IO/write-pointer failures (`-EIO`). Active-zone reservation and finishing are stateful across multiple devices. Data profiles without `stripe_root` are rejected in several paths. Study this together with block-group runtime flags (`BLOCK_GROUP_FLAG_*`) and `physical_map` ownership.

## `sources/bpf-next/fs/btrfs/zoned.h`
- Purpose: public zoned-mode API and helper layer, with full implementations declared under `CONFIG_BLK_DEV_ZONED` and no-op / fallback stubs otherwise.
- Important symbols: `struct btrfs_zoned_device_info` (zone size/count, active-zone accounting, bitmaps, cached superblock zones); exported zoned operations such as `btrfs_get_dev_zone_info`, `btrfs_load_block_group_zone_info`, `btrfs_zone_activate`, `btrfs_zone_finish`, `btrfs_reset_unused_block_groups`, and `btrfs_show_zoned_stats`.
- Inline helpers: `btrfs_dev_is_sequential`, `btrfs_dev_is_empty_zone`, empty-zone bit setters, device/superblock zone-type checks, zone-reset eligibility checks, zoned metadata/data-reloc lock wrappers, and `btrfs_zoned_bg_is_full`.
- Dependencies: block/zoned headers plus Btrfs device, block-group, inode, and disk-io headers.
- Integration role: central abstraction boundary for the rest of Btrfs. Callers can compile against a uniform API while zoned support is either real or stubbed out based on kernel config.
- Risks/study notes: dual-mode behavior is important. In non-zoned builds, many helpers silently succeed or return default values, so callers must rely on `btrfs_is_zoned()`/feature flags for meaning. The bitmap-based helpers assume `device->zone_info` is initialized and geometry-consistent.

## `sources/bpf-next/fs/btrfs/zstd.c`
- Purpose: zstd compression backend with a more elaborate workspace manager than zlib: per-level idle lists, a global LRU, reclaim timer, and bounded reuse across compression levels.
- Important symbols: `zstd_get_btrfs_parameters()`, `struct workspace`, `struct zstd_workspace_manager`, `zstd_alloc_workspace_manager()`, `zstd_get_workspace()`, `zstd_put_workspace()`, `zstd_compress_bio()`, `zstd_decompress_bio()`, `zstd_decompress()`, and `btrfs_zstd_compress`.
- Workspace policy: `zstd_calc_ws_mem_sizes()` precomputes monotonic workspace sizes so higher-level workspaces can safely satisfy lower-level requests; `clip_level()` folds negative fast levels and level 1 into shared sizing buckets; one max-level workspace is effectively protected to preserve forward progress under pressure.
- Dependencies: Linux zstd streaming APIs, timer/waitqueue/list/bitmap primitives, and the same Btrfs bio/folio compression helpers used by other backends.
- Integration role: alternate compression engine plugged into the common Btrfs compression workspace framework, with level-aware caching and reclaim behavior tuned for kernel memory pressure.
- Risks: workspace lifetime is split across idle lists, LRU list, and `req_level` state, so reuse/reclaim bugs would be subtle; failed allocation sleeps waiting for a workspace rather than failing immediately; compression aborts on expansion similarly to zlib; direct decompression zero-fills short output and treats underproduction as `-EIO`.
