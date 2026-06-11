## `sources/bpf-next/fs/fat/cache.c`
- Purpose: per-inode FAT cluster-chain cache and block mapping helpers. It accelerates repeated file-cluster to disk-cluster walks and backs `fat_bmap()`/read-write path mapping.
- Important symbols: `FAT_MAX_CACHE` caps entries at 8; `struct fat_cache` stores a file-cluster start, disk-cluster start, and contiguous run length; `fat_cache_lookup()`, `fat_cache_add()`, `fat_cache_inval_inode()` implement LRU-like lookup/invalidate; `fat_get_cluster()` is the main chain walker; `fat_bmap()` handles root-dir special cases and EOF checks.
- Dependencies: uses `MSDOS_I(inode)` cache state from `fat.h`, FAT entry I/O via `fat_ent_read()`/`fatent_*`, cluster validation via `fat_valid_entry()`, and error reporting via `fat_fs_error*()`.
- Integration role: sits on the hot path for `inode.c` block mapping, directory reads in `dir.c`, truncation/free in `file.c`, and cluster extension logic elsewhere. `fat_get_mapped_cluster()` converts cluster results into physical sector runs.
- Risks: cache allocation races are handled with recheck-after-alloc, but correctness depends on `cache_valid_id` invalidation discipline; loop detection is bounded by `s_maxbytes >> cluster_bits`; EOF vs invalid-free entries are distinguished and can produce different caller behavior.
- Study notes: pay attention to the two coordinate systems: `fclus` is cluster index within file, `dclus` is FAT cluster number on disk. `fat_get_cluster()` may return `FAT_ENT_EOF` rather than hard error when traversal ends before the requested logical cluster.

## `sources/bpf-next/fs/fat/dir.c`
- Purpose: FAT/VFAT directory entry scanning, long-name parsing, readdir/ioctl enumeration, empty-directory checks, and insertion/removal/allocation of directory slots.
- Important symbols: `fat_get_entry()`/`fat__get_entry()` iterate directory entries through `fat_bmap()`; `fat_parse_long()` reconstructs VFAT LFN slot chains; `fat_parse_short()` decodes 8.3 names; `fat_search_long()` resolves a name to `fat_slot_info`; `fat_add_entries()` and `fat_remove_entries()` mutate directory contents; `fat_alloc_new_dir()` creates `.` and `..`.
- Dependencies: relies on `fat_bmap()`, inode lookup via `fat_iget()`, cluster allocation/freeing via `fat_alloc_clusters()`/`fat_free_clusters()`, chain growth via `fat_chain_add()`, timestamp conversion via `fat_time_unix2fat()`, and mount options/NLS tables from `msdos_sb_info`.
- Integration role: this is the shared directory engine used by both `namei_msdos.c` and `namei_vfat.c`. It bridges raw on-disk slots and higher-level inode construction (`fat_build_inode()`), as well as ioctl-based legacy VFAT directory reads.
- Risks: LFN parsing is stateful and tolerant of malformed chains by falling back to short names; directory modification is multi-stage and crash windows exist between shortname removal and longname cleanup or between cluster initialization and chain attachment; sync behavior depends on `IS_DIRSYNC`.
- Study notes: `fat_slot_info` is the key handoff structure for create/rename/unlink flows. `fat_make_i_pos()` creates stable on-disk identifiers used later for inode hashing and NFS handles.

## `sources/bpf-next/fs/fat/fat.h`
- Purpose: core FAT internal header defining mount options, in-memory superblock/inode state, helper inlines, and cross-file function contracts.
- Important symbols: `struct fat_mount_options`, `struct msdos_sb_info`, `struct msdos_inode_info`, and `struct fat_slot_info` define most shared state; helpers like `MSDOS_SB()`, `MSDOS_I()`, `is_fat12/16/32()`, `fat_make_mode()`, `fat_make_attrs()`, `fat_checksum()`, `fat_clus_to_blknr()`, `fat_get_start()`/`fat_set_start()` encode critical on-disk rules.
- Dependencies: pulls in Linux buffer, NLS, ratelimit, MSDOS on-disk format, and fs_context parsing headers. Function prototypes connect all FAT submodules: cache, dir, FAT entry access, file ops, inode handling, misc/time logic, and NFS export support.
- Integration role: establishes the ABI-like internal contract of the FAT subsystem. Many concurrency and lifetime assumptions are visible here, including cache lock fields, hash tables, `truncate_lock`, and metadata buffer tracking.
- Risks: several invariants are implicit in fields rather than type-safe APIs, especially `mmu_private`, `i_start`/`i_logstart`, `cache_valid_id`, and `i_pos`; misuse across files can corrupt chain traversal or inode identity.
- Study notes: this file is the best map of subsystem structure. Trace call graphs from the extern groups at the bottom to understand layering: `fatent` for FAT table access, `cache` for mapping acceleration, `dir` for slot manipulation, `inode` for VFS integration, `misc` for error/time/update helpers.

## `sources/bpf-next/fs/fat/fat_test.c`
- Purpose: KUnit coverage for FAT checksum and timestamp conversion/truncation helpers.
- Important symbols: `fat_checksum_test()`, parameterized `fat_time_fat2unix_test()`, `fat_time_unix2fat_test()`, clamp tests, `fat_time_unix2fat_no_csec_test()`, and `fat_truncate_atime_test()`. Testcase tables encode boundary dates, leap years, timezone offsets, odd-second VFAT centiseconds, and truncation semantics.
- Dependencies: only visible dependency is `fat.h`, but exercised functions are exported from `misc.c`: `fat_checksum()`, `fat_time_fat2unix()`, `fat_time_unix2fat()`, `fat_truncate_atime()`.
- Integration role: validates the most format-sensitive pure logic in the FAT core without needing mounted filesystems or block devices. This is especially useful because many runtime paths depend on these conversions for inode timestamps and on-disk directory entries.
- Risks: coverage is intentionally narrow; no tests here exercise directory parsing, cluster allocation, or mount-option parsing. The fake superblock setup only initializes timezone fields, so failures elsewhere would not surface.
- Study notes: the tables double as executable documentation for FAT’s valid time range and timezone interpretation. The clamp tests show explicit saturation behavior outside 1980-2107.

## `sources/bpf-next/fs/fat/fatent.c`
- Purpose: low-level FAT table entry access, mutation, allocation/free scanning, free-space counting, and TRIM support across FAT12/16/32 variants.
- Important symbols: `struct fatent_operations` abstracts per-format access; `fat_ent_access_init()` selects `fat12_ops`/`fat16_ops`/`fat32_ops`; `fat_ent_read()` and `fat_ent_write()` are the primary entry APIs; `fat_alloc_clusters()` and `fat_free_clusters()` manage chain allocation/freeing; `fat_count_free_clusters()` and `fat_trim_fs()` scan free entries with readahead.
- Dependencies: uses superblock geometry from `msdos_sb_info`, metadata dirty tracking (`mmb_mark_buffer_dirty`), discard support via `sb_issue_discard()`, and cluster-to-block conversion via `fat_clus_to_blknr()`.
- Integration role: this file is the only visible layer that understands the FAT table bit encoding itself. Higher layers such as `cache.c`, `misc.c`, `inode.c`, and directory creation all build on these primitives.
- Risks: FAT12 handling is special and protected by a global `fat12_entry_lock` because entries straddle bytes; write paths must mirror updates across all FAT copies; allocation/freeing updates `free_clusters`/`prev_free` heuristically and incorrect sync could desynchronize FSINFO.
- Study notes: read the variant ops tables first, then `fat_ent_read()`/`fat_ent_write()`, then allocator/free paths. The readahead helper `fatent_ra` is only for whole-table scans, not normal cluster-chain traversal.

## `sources/bpf-next/fs/fat/file.c`
- Purpose: FAT regular-file VFS operations: ioctls, fsync, fallocate, truncate/freeing cluster chains, attribute handling, and mode/time policy.
- Important symbols: `fat_generic_ioctl()` dispatches FAT-specific ioctls including FITRIM; `fat_file_operations` exposes `release`, `fsync`, and `fallocate`; `fat_fallocate()` supports only `FALLOC_FL_KEEP_SIZE` or expanding allocation; `fat_free()` and `fat_truncate_blocks()` shrink/free cluster chains; `fat_getattr()` and `fat_setattr()` implement FAT-specific stat/setattr semantics.
- Dependencies: uses cluster mapping/freeing via `fat_get_cluster()`, `fat_ent_*()`, `fat_free_clusters()`, metadata sync helpers `mmb_*`, time truncation via `fat_truncate_time()`, and permission checks from generic VFS/security helpers.
- Integration role: this is the file-oriented policy layer above `inode.c` block mapping and `fatent.c` chain mutation. It translates generic VFS requests into FAT-compatible behavior, especially around immutable/system attributes and timestamp granularity.
- Risks: `fat_free()` updates on-disk inode state before freeing clusters, so failures can leave partial progress; keep-size fallocate allocates clusters without zeroing, depending on later semantics; FAT mode semantics intentionally reject or silently ignore some UNIX chmod/chown patterns.
- Study notes: watch the distinction between `i_size`, `i_blocks`, and `mmu_private`. `mmu_private` tracks physically allocated logical size and is central to allocation/truncate correctness.

## `sources/bpf-next/fs/fat/inode.c`
- Purpose: FAT superblock mount path, inode allocation/fill/writeback/eviction, block mapping for page cache and DIO, mount-option parsing, and filesystem registration lifecycle.
- Important symbols: `fat_fill_super()` is the main mount constructor; `fat_fill_inode()` populates VFS inodes from raw directory entries; `fat_get_block()`/`__fat_get_block()` implement block mapping plus cluster growth; `fat_aops` wires read/write/readahead/direct-IO; `fat_attach()`/`fat_detach()`/`fat_iget()` manage inode and directory hash tables; `fat_parse_param()`/`fat_init_fs_context()` build mount configuration.
- Dependencies: depends heavily on every other FAT module: mapping via `fat_bmap()`, directory sizing via `fat_get_cluster()` and `fat_subdirs()`, FAT entry access via `fat_ent_access_init()`, time conversion via `fat_time_*`, NLS loading, and export ops from `nfs.c`.
- Integration role: this is the subsystem hub. It binds on-disk FAT geometry to VFS superblock/inode operations, exposes address-space operations for regular files, and owns mount/remount/unmount behavior.
- Risks: mount-time BPB parsing has many geometry assumptions; root directory handling differs between FAT12/16 and FAT32; inode writeback retries on moving `i_pos`, but stale or unhashed entries are intentionally silently skipped; fallocate cleanup on eviction can still warn about corruption if final writeback fails.
- Study notes: separate the file into four concerns when reading: block I/O mapping, inode identity/hash management, mount/BPB parsing, and option parsing. The `fat_bios_param_block` is a normalized copy of the on-disk boot sector, not the boot sector itself.

## `sources/bpf-next/fs/fat/misc.c`
- Purpose: shared FAT misc helpers for error policy, FSINFO flushing, cluster-chain extension, timestamp conversion/truncation, and multi-buffer sync.
- Important symbols: `__fat_fs_error()` enforces `errors=` mount policy; `_fat_msg()` formats messages; `fat_clusters_flush()` writes FAT32 FSINFO counters; `fat_chain_add()` appends new clusters to an inode’s chain; `fat_time_fat2unix()`, `fat_time_unix2fat()`, `fat_truncate_atime()`, `fat_truncate_time()`, `fat_update_time()` encode FAT timestamp rules; `fat_sync_bhs()` flushes buffer-head arrays.
- Dependencies: uses mount options from `msdos_sb_info`, FAT entry access for chain extension, and VFS inode timestamp setters. Exported time helpers are exercised by `fat_test.c`.
- Integration role: this file provides cross-cutting primitives consumed throughout the subsystem: allocation and directory creation call `fat_chain_add()`, inode/file paths call time helpers, and mount/unmount or writeback can flush FSINFO.
- Risks: FAT timestamp handling is lossy by design: 2-second mtime granularity and day-granularity atime; `fat_chain_add()` warns and invalidates cache if computed cluster count and `i_blocks` diverge, signaling latent metadata inconsistency.
- Study notes: the timezone logic is inverted through `fat_tz_offset()` and worth reading slowly. FAT stores local times, so conversion must apply configured `time_offset` or `sys_tz`.

## `sources/bpf-next/fs/fat/namei_msdos.c`
- Purpose: MSDOS-flavor pathname handling and inode operations for short-name-only semantics.
- Important symbols: `msdos_format_name()` validates and converts user names into 8.3 uppercase padded form; `msdos_find()` resolves names via `fat_scan()` and `ATTR_HIDDEN` rules; `msdos_lookup/create/mkdir/unlink/rmdir/rename()` implement directory operations; `msdos_dentry_operations` hashes/compares by formatted 8.3 name.
- Dependencies: reuses generic FAT directory helpers from `dir.c`, inode builders from `inode.c`, timestamp/update helpers, and mount options like `name_check`, `dotsOK`, and `nocase`.
- Integration role: this is the msdos-specific policy layer plugged into `fat_fill_super()` through `setup()`. It supplies `dir_ops`, dentry hashing, and filesystem-type registration for `"msdos"`.
- Risks: rename is complex and has manual rollback/corruption paths when moving directories across parents because `..` and inode position hashes both must be updated; user-visible dotfile behavior is mount-option dependent rather than native FAT metadata.
- Study notes: `msdos_format_name()` is the core ruleset for classic FAT names. Compare it with VFAT shortname generation in `namei_vfat.c` to see where semantics diverge.

## `sources/bpf-next/fs/fat/namei_vfat.c`
- Purpose: VFAT long-name aware pathname handling, dentry validation/comparison, shortname alias generation, and VFAT-specific create/rename/delete directory operations.
- Important symbols: `vfat_revalidate*()` manage negative-dentry validity using inode iversion; `vfat_hash/hashi` and `vfat_cmp/cmpi` implement case-sensitive or case-insensitive dentry behavior; `vfat_create_shortname()` derives unique 8.3 aliases; `xlate_to_uni()` and `vfat_build_slots()` create LFN slot chains plus short entry; `vfat_rename()` and `vfat_rename_exchange()` handle normal and exchange renames.
- Dependencies: relies on `dir.c` for slot allocation/search/removal, `fat_checksum()` for LFN alias checksum, NLS conversion tables from mount state, and inode attach/detach/writeback from `inode.c`.
- Integration role: this is the VFAT policy layer used when mounting `"vfat"`. It decides case-sensitivity behavior, longname encoding, alias collision resolution, and rename semantics layered on the shared FAT directory engine.
- Risks: name conversion mixes UTF-8 or NLS paths with escape-sequence handling; alias generation uses heuristics and randomized suffix fallback, so behavior depends on directory contents and jiffies; rename/exchange has nontrivial rollback paths if `..` updates or inode-position sync fails.
- Study notes: the separation between longname storage and shortname alias is central. Even “short-looking” names may still require LFN slots depending on case or character set rules.

## `sources/bpf-next/fs/fat/nfs.c`
- Purpose: FAT export/NFS support, including file handle encoding/decoding, parent reconstruction, and special no-stale read-only mode.
- Important symbols: `struct fat_fid` encodes inode and parent identity; `fat_dget()` looks up directory inodes by `i_logstart`; `fat_ilookup()`/`__fat_nfs_get_inode()` bridge file handles back to inodes; `fat_encode_fh_nostale()`, `fat_fh_to_*`, and `fat_get_parent()` implement export operations; `fat_rebuild_parent()` reconstructs disconnected parents from `..` and directory scans.
- Dependencies: depends on inode hash lookups (`fat_iget()`, `fat_build_inode()`), directory cluster lookup via `fat_get_dotdot_entry()`, and `fat_scan_logstart()` from `dir.c`.
- Integration role: wired into `fat_fill_super()` through `sb->s_export_op`, with alternate behavior when `nfs=nostale_ro` is enabled. It is the layer that turns FAT’s unstable directory layout into something NFS can re-find.
- Risks: inode identity is weaker than Unix filesystems because FAT lacks native inode numbers; no-stale mode depends on stable `i_pos` and read-only assumptions; parent rebuild is heuristic and directory corruption or duplicate linkage could break it.
- Study notes: `i_pos` is the crucial exported identity in nostale mode, while normal mode falls back to VFS inode numbering. This file makes the inode/directory hash tables in `inode.c` materially important.

## `sources/bpf-next/fs/fcntl.c`
- Purpose: generic VFS `fcntl` implementation, not FAT-specific, but relevant because FAT file and directory ops plug into generic lease, async, and flag-setting infrastructure.
- Important symbols: `setfl()` applies mutable open flags; `do_fcntl()` dispatches the main command set; `f_setown`/`f_getown` and related helpers manage SIGIO ownership; `fasync_*` manages async notification lists; syscall frontends are `SYSCALL_DEFINE3(fcntl)` and compat variants.
- Dependencies: uses generic VFS/filelock/security/pipe/memfd/poll infrastructure. FAT integration points visible in this subset are indirect: FAT file ops provide `.setlease`, `.unlocked_ioctl`, `.compat_ioctl`, and regular file descriptors can still flow through this code.
- Integration role: acts as the VFS-side command engine that FAT inherits for commands not handled by FAT-specific ioctls. FAT’s `fat_generic_ioctl()` is invoked through file ops, while `fcntl.c` covers orthogonal descriptor semantics like `F_SETFL`, `F_SETOWN`, and leases.
- Risks: broad syscall surface with many compat/user-copy paths; semantics depend on file mode bits like `FMODE_PATH`, `FMODE_CAN_ODIRECT`, and installed file ops. For FAT study, the main risk is assuming these behaviors live in FAT when they are generic.
- Study notes: only use this file to understand how FAT-exposed file descriptors interact with generic `fcntl` machinery. The FAT-specific behavior itself is in `file.c`, not here.
