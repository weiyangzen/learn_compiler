## `sources/bpf-next/fs/ntfs/super.c`
- Purpose: main superblock/mount lifecycle for the legacy `fs/ntfs` driver: parse mount options, validate boot sector, initialize `struct ntfs_volume`, open critical metadata files, expose `super_operations`, and tear the volume down cleanly.
- Important symbols/config:
  - Mount option parsing via `ntfs_parameters[]`, `ntfs_parse_param()`, and `ntfs_reconfigure()`.
  - Error policy enums `ON_ERRORS_*`, propagated through `vol->on_errors` and `ntfs_handle_error()`.
  - Global/shared state: `default_upcase`, `ntfs_nr_upcase_users`, `ntfs_wq`, slab caches, `DEFINE_MUTEX(ntfs_lock)`.
  - Mount path centers on `read_ntfs_boot_sector()`, `parse_ntfs_boot_sector()`, `ntfs_setup_allocators()`, `load_system_files()`, `ntfs_fill_super()`.
- Dependencies/integration:
  - Heavy dependency on NTFS metadata helpers from `logfile.h`, `quota.h`, `index.h`, `ea.h`, `volume.h`, plus VFS/block-layer APIs.
  - Integrates boot-sector parsing with later inode-based metadata loading (`$MFT`, `$MFTMirr`, `$Bitmap`, `$Volume`, `$LogFile`, `$Secure`, `$Extend`, `$Quota`).
  - Uses a workqueue (`precalc_free_clusters`) to populate free-cluster accounting asynchronously after mount.
- Risks:
  - Error handling is highly stateful with long unwind paths; correctness depends on precise `iput()`/`kvfree()` sequencing.
  - Remount and shutdown behavior depends on NTFS volume flags, logfile cleanup, and Windows hibernation detection; bad metadata can force read-only mode or `NVolErrors`.
  - Free-space accounting is eventually initialized in background, so callers wait on `free_waitq` until `NVolFreeClusterKnown`.
- Study notes:
  - Read `ntfs_fill_super()` first, then `load_system_files()`, then the helpers for boot-sector parsing and cleanup.
  - Distinguish legacy `fs/ntfs` behavior here from the newer `fs/ntfs3` driver; both coexist in this subset but have different architectures.

## `sources/bpf-next/fs/ntfs/sysctl.c`
- Purpose: debug-only sysctl registration for the legacy NTFS driver.
- Important symbols/config:
  - Built only under `DEBUG` and `CONFIG_SYSCTL`.
  - Exposes `/proc/sys/fs/ntfs/ntfs-debug` backed by `debug_msgs`.
  - Entry point is `ntfs_sysctl(int add)`.
- Dependencies/integration:
  - Depends on `sysctl.h`/`proc_fs.h` kernel sysctl APIs and the driver’s `debug.h`.
  - Called from `init_ntfs_fs()` / `exit_ntfs_fs()` in `super.c`.
- Risks:
  - Minimal runtime risk; feature disappears entirely in non-debug or no-sysctl builds.
- Study notes:
  - This file is purely optional diagnostics plumbing, not functional filesystem logic.

## `sources/bpf-next/fs/ntfs/sysctl.h`
- Purpose: compile-time wrapper around NTFS sysctl support.
- Important symbols/config:
  - Declares `ntfs_sysctl(int add)` only when `DEBUG && CONFIG_SYSCTL`.
  - Otherwise provides an inline stub returning `0`.
- Dependencies/integration:
  - Lets call sites in `super.c` ignore build-variant differences.
- Risks:
  - None beyond conditional compilation hiding missing functionality in non-debug builds.
- Study notes:
  - This is a typical kernel pattern for optional subsystems.

## `sources/bpf-next/fs/ntfs/time.h`
- Purpose: inline conversion between Linux `timespec64` and NTFS 100 ns timestamps.
- Important symbols/config:
  - `NTFS_TIME_OFFSET` encodes the 1601-to-1970 epoch delta.
  - `utc2ntfs()`, `get_current_ntfs_time()`, `ntfs2utc()`.
- Dependencies/integration:
  - Uses `ktime_get_coarse_real_ts64()` and `div_s64_rem()`.
  - Intended for on-disk timestamp fields elsewhere in the NTFS driver.
- Risks:
  - Uses coarse real time for “current time”, so precision is intentionally limited.
  - Conversion assumes NTFS timestamp semantics without extra timezone handling.
- Study notes:
  - Straightforward arithmetic; useful as a reference when reading inode timestamp serialization.

## `sources/bpf-next/fs/ntfs/unistr.c`
- Purpose: Unicode/NLS string handling for the legacy NTFS driver: comparison, collation, duplication, and NLS<->UTF-16LE conversion.
- Important symbols/config:
  - Comparison/collation: `ntfs_are_names_equal()`, `ntfs_collate_names()`, `ntfs_ucsncmp()`, `ntfs_ucsncasecmp()`, `ntfs_names_are_equal()`.
  - Conversion: `ntfs_nlstoucs()`, `ntfs_ucstonls()`.
  - Allocation helpers: `ntfs_ucsndup()`, internal `ntfs_ucsnlen()`.
  - `legal_ansi_char_array` is used to reject Windows-invalid low-ASCII characters during collation.
- Dependencies/integration:
  - Tied to `struct ntfs_volume` for `nls_map`, `nls_utf8`, and `ntfs_name_cache`.
  - Uses the per-volume upcase table for case-folded comparisons.
- Risks:
  - File assumes UTF-16 data is stored little-endian throughout.
  - Conversion behavior differs between UTF-8 fast path and generic NLS table callbacks.
  - Invalid-character checks in collation only cover the low-ASCII table explicitly encoded here.
- Study notes:
  - Important split: “comparison” functions operate on on-disk UTF-16LE, while conversion functions bridge VFS-visible byte strings and NTFS names.
  - `ntfs_nlstoucs()` and `ntfs_ucstonls()` are central for name I/O and label handling.

## `sources/bpf-next/fs/ntfs/upcase.c`
- Purpose: generate the default NTFS uppercase mapping table used for case-insensitive comparisons.
- Important symbols/config:
  - Single exported routine: `generate_default_upcase()`.
  - Table construction is driven by three static datasets: range-add rules, alternating-pair rules, and explicit word overrides.
- Dependencies/integration:
  - Consumed by `super.c` as the global fallback/shared `default_upcase`.
  - Output is UTF-16LE (`__le16`) and sized by `default_upcase_len` from other headers.
- Risks:
  - Hardcoded mapping tables must match NTFS expectations; any mistake changes namespace comparison behavior.
- Study notes:
  - This file is pure table generation; read it alongside `load_and_init_upcase()` in `super.c` and the comparison logic in `unistr.c`.

## `sources/bpf-next/fs/ntfs/volume.h`
- Purpose: define the legacy driver’s in-memory volume state and its flag/allocator helpers.
- Important symbols/config:
  - `struct ntfs_volume` carries mount options, geometry, metadata inodes, NLS/upcase/attrdef tables, free-space counters, work item state, and delayed-allocation bookkeeping.
  - Bitflag API generated by `DEFINE_NVOL_BIT_OPS(...)`, exposing `NVolErrors`, `NVolDiscard`, `NVolDisableSparse`, etc.
  - Inline helpers manage free cluster/MFT counters and `dirty_clusters`.
- Dependencies/integration:
  - Core shared header for `super.c` and other NTFS subsystems.
  - Wait-based helpers rely on `free_waitq` and `NVolFreeClusterKnown`.
- Risks:
  - Free-space and free-MFT accounting is coupled to asynchronous initialization and atomic counters; callers must respect the wait protocol.
  - `flags` combines mount policy and runtime state, so misuse can change writeability/error semantics.
- Study notes:
  - Treat this as the map for `vol` fields referenced throughout `super.c`.
  - The bitop macros explain many opaque `NVol*` calls in other files.

## `sources/bpf-next/fs/ntfs3/Kconfig`
- Purpose: Kconfig surface for the newer `ntfs3` driver.
- Important symbols/config:
  - `NTFS3_FS`: enables the driver, depends on `!NTFS_FS || m`, selects `BUFFER_HEAD`, `NLS`, `LEGACY_DIRECT_IO`.
  - `NTFS3_64BIT_CLUSTER`: optional 64-bit cluster support on 64-bit builds, explicitly incompatible with Windows mounting.
  - `NTFS3_LZX_XPRESS`: enables external compression formats.
  - `NTFS3_FS_POSIX_ACL`: enables Linux-only POSIX ACL support.
- Dependencies/integration:
  - Build-time switches affect object selection and runtime feature support in `Makefile`/source.
- Risks:
  - `NTFS3_64BIT_CLUSTER` produces volumes Windows cannot mount.
  - ACL behavior is Linux-specific and ignored by Windows.
- Study notes:
  - This file documents intended feature boundaries better than the code does.

## `sources/bpf-next/fs/ntfs3/Makefile`
- Purpose: build rules and warning policy for `ntfs3`.
- Important symbols/config:
  - Enables a relatively strict warning set via `subdir-ccflags-y` and conditional compiler options.
  - Builds monolithic `ntfs3.o` from the listed source set.
  - Adds `lib/decompress_common.o`, `lzx_decompress.o`, `xpress_decompress.o` when `CONFIG_NTFS3_LZX_XPRESS=y`.
- Dependencies/integration:
  - Encodes the module composition for the `ntfs3` filesystem and ties optional compression support to Kconfig.
- Risks:
  - Warning suppressions (`-Wno-sign-compare`, `-Wno-type-limits`, etc.) indicate known code patterns that may hide some defects.
- Study notes:
  - Useful for quickly locating which files are part of the core runtime versus optional decompression support.

## `sources/bpf-next/fs/ntfs3/attrib.c`
- Purpose: core attribute storage engine for `ntfs3`; manages resident/nonresident attributes, runlists, allocation/deallocation, delayed allocation, compression/sparseness, and range mutation.
- Important symbols/config:
  - Preallocation heuristics: `NTFS_MIN_LOG2_OF_CLUMP`, `NTFS_MAX_LOG2_OF_CLUMP`, `get_pre_allocated()`.
  - Run loading/allocation: `attr_load_runs()`, `attr_allocate_clusters()`, `run_deallocate_ex()`.
  - Size/form transitions: `attr_make_nonresident()`, `attr_set_size_res()`, `attr_set_size_ex()`, `attr_force_nonresident()`.
  - Block mapping/data path: `attr_data_get_block()`, `attr_data_get_block_locked()`, `attr_data_write_resident()`.
  - Compression/sparse helpers: `attr_is_frame_compressed()`, `attr_allocate_frame()`, `attr_wof_frame_info()`.
  - Range mutation: `attr_collapse_range()`, `attr_punch_hole()`, `attr_insert_range()`.
- Dependencies/integration:
  - Sits at the center of file/data management, depending on runlist helpers, MFT record packing, attribute-list support, delayed-allocation accounting, and block I/O (`blkdev_issue_zeroout`).
  - Integrates directly with inode size/bytes accounting and parent-directory duplicate info updates.
- Risks:
  - Very high complexity: many paths mutate on-disk metadata and in-memory runlists together, with partial rollback and fallback to `_ntfs_bad_inode()` on irrecoverable inconsistency.
  - Delayed allocation (`run_da`), attribute-list growth, and compressed-frame alignment all create re-entry/retry paths where layout can change mid-operation.
  - Special LCN sentinels (`SPARSE_LCN`, `DELALLOC_LCN`, `RESIDENT_LCN`, `EOF_LCN`, `COMPRESSED_LCN`) are semantically dense and easy to misuse.
- Study notes:
  - Start with `attr_set_size_ex()` and `attr_data_get_block_locked()`; they expose most invariants.
  - Track the distinction between `data_size`, `valid_size`, `alloc_size`, and `total_size`.
  - For compressed/sparse files, frame alignment via `attr->nres.c_unit` is critical.

## `sources/bpf-next/fs/ntfs3/attrlist.c`
- Purpose: manage NTFS attribute lists (`ATTR_LIST`) for inodes whose attributes span multiple MFT records.
- Important symbols/config:
  - Lifecycle: `ntfs_load_attr_list()`, `al_destroy()`, `al_update()`.
  - Traversal/search: `al_enumerate()`, `al_find_le()`, `al_find_ex()`, `al_find_le_to_insert()`.
  - Mutation: `al_add_le()`, `al_remove_le()`.
- Dependencies/integration:
  - Depends on `attr_set_size_ex()` for resizing the on-disk list attribute and on runlist I/O for nonresident lists.
  - Search ordering relies on NTFS sort order by type, name, then VCN.
- Risks:
  - Heavily assumption-driven: list entry sizes, name offsets, sorted ordering, and VCN progression must all remain valid.
  - Corruption handling is defensive but coarse; invalid structures often lead to hard failure.
- Study notes:
  - This is the metadata counterpart to `attrib.c`; read them together.
  - `al_add_le()` shows the full flow: grow in-memory list, resize attribute, then persist.

## `sources/bpf-next/fs/ntfs3/bitfunc.c`
- Purpose: low-level helpers to test whether arbitrary bit ranges are all clear or all set.
- Important symbols/config:
  - `are_bits_clear()`
  - `are_bits_set()`
  - Uses `fill_mask[]`, `zero_mask[]`, and `BITS_IN_SIZE_T`.
- Dependencies/integration:
  - Used by bitmap-management code for free/used-range checks.
  - Optimizes by aligning to `size_t` boundaries when possible.
- Risks:
  - Correctness depends on careful handling of partial bytes/words and on callers supplying valid bit ranges.
- Study notes:
  - Small but performance-sensitive utility; good to understand before reading `bitmap.c`.

## `sources/bpf-next/fs/ntfs3/bitmap.c`
- Purpose: free-space bitmap manager for `ntfs3`, with both on-disk bitmaps and in-memory free-extent trees.
- Important symbols/config:
  - Internal extent cache node `struct e_node` stored in two rbtrees: by start and by length.
  - Init/teardown: `ntfs3_init_bitmap()`, `ntfs3_exit_bitmap()`, `wnd_init()`, `wnd_close()`, `wnd_rescan()`.
  - Mutation/query: `wnd_set_free()`, `wnd_set_used()`, `wnd_set_used_safe()`, `wnd_is_free()`, `wnd_is_used()`, `wnd_find()`, `wnd_extend()`, `wnd_zone_set()`.
  - Trim/discard: `ntfs_trim_fs()`.
  - Little-endian bitmap ops: `ntfs_bitmap_set_le()`, `ntfs_bitmap_clear_le()`, `ntfs_bitmap_weight_le()`.
- Dependencies/integration:
  - Depends on runlist translation from bitmap VBO to disk LBO, buffer-head I/O, discard support, and `used.bitmap` bookkeeping in `ntfs_sb_info`.
  - Serves as the allocator substrate used by `attrib.c` and other space-management code.
- Risks:
  - The cache can degrade to partially trusted mode via `wnd->uptodated = -1`, forcing mixed tree/bitmap scanning behavior.
  - Maintaining two synchronized rbtrees plus per-window free counts is error-prone.
  - Zone reservation (`zone_bit`/`zone_end`) adds allocator policy state beyond raw bitmap truth.
- Study notes:
  - `wnd_find()` is the main allocator policy function; it combines hints, largest-extent heuristics, bitmap scanning, and optional immediate marking.
  - `wnd_rescan()` explains how the extent trees are rebuilt from disk.

## `sources/bpf-next/fs/ntfs3/debug.h`
- Purpose: debug/logging surface for `ntfs3`.
- Important symbols/config:
  - Pointer helpers `Add2Ptr` and `PtrOffset`.
  - Logging frontends `ntfs_printk()` / `ntfs_inode_printk()` when `CONFIG_PRINTK` is enabled.
  - Macros `ntfs_err`, `ntfs_warn`, `ntfs_info`, `ntfs_notice`, and inode-specific variants.
- Dependencies/integration:
  - Used throughout `ntfs3` for structured logging without embedding prefix logic in every file.
- Risks:
  - Minimal; mostly compile-time abstraction.
- Study notes:
  - `Add2Ptr`/`PtrOffset` are pervasive in on-disk-structure walking across `ntfs3`.

## `sources/bpf-next/fs/ntfs3/dir.c`
- Purpose: directory/name handling for `ntfs3`: UTF-16/NLS conversions, indexed lookup, directory iteration, and directory entry counting.
- Important symbols/config:
  - String conversion: `ntfs_utf16_to_nls()`, `_utf8s_to_utf16s()`, `ntfs_nls_to_utf16()`.
  - Lookup: `dir_search_u()`.
  - Readdir pipeline: `ntfs_dir_emit()`, `ntfs_read_hdr()`, `ntfs_readdir()`.
  - Counting helpers: `ntfs_dir_count()`, `dir_is_empty()`.
  - Exports `ntfs_dir_operations`.
- Dependencies/integration:
  - Depends on index traversal APIs (`indx_*`), inode lookup (`ntfs_iget5`), NLS tables, and NTFS duplicate filename metadata.
  - Converts on-disk UTF-16 names into userspace-visible names during enumeration.
- Risks:
  - Name conversion may truncate or substitute `_` for unconvertible characters; behavior varies with the selected NLS table versus UTF-8 mode.
  - `readdir()` intentionally uses unsorted enumeration and special handling for directories modified during iteration; semantics are practical, not strictly stable/portable.
  - Type inference from directory entries is approximate unless extra inode reads occur.
- Study notes:
  - `ntfs_readdir()` is a good example of `ntfs3`’s index-root + index-allocation traversal model.
  - The comments on mutated-directory iteration are unusually detailed and explain why behavior diverges from naive POSIX expectations.
