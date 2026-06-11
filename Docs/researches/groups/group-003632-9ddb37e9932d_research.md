## `sources/bpf-next/fs/ntfs/inode.h`
- Purpose: defines the NTFS in-memory inode extension layered on top of VFS `struct inode`, plus inode-state bit helpers and inode lifecycle/API declarations.
- Important symbols: `struct ntfs_inode` is the central state carrier: size/runlist/MFT locks, cached sizes (`data_size`, `initialized_size`, `allocated_size`), attribute identity (`type`, `name`, `name_len`), extent linkage (`nr_extents`, `ext`), and special per-kind state in `itype.index` / `itype.compressed`. `enum { NI_* }` defines the inode state machine. `NINO_FNS` / `TAS_NINO_FNS` generate the bitops API such as `NInoNonResident()`, `NInoSetDirty()`, `NInoTestSetFileNameDirty()`.
- Dependencies: relies on kernel inode/folio/locking primitives and NTFS types like `struct ntfs_volume`, `struct runlist`; includes `debug.h`.
- Integration role: this header is the contract used by inode lookup, attribute I/O, truncation, extent attachment, stat/setattr, MFT writeback, and iomap-facing code. `NTFS_I()` / `VFS_I()` bridge VFS and NTFS layers.
- Risks: many fields are protected by different locks (`size_lock`, `mrec_lock`, `runlist.lock`, `extent_lock` elsewhere), so correctness depends on strict lock discipline. The `nr_extents`/`ext` union and fake-inode semantics (`NI_Attr`) are easy misuse points. `ntfs_commit_inode()` ignores `__ntfs_write_inode()` return value.
- Study notes: track how `initialized_size` vs `data_size` vs `allocated_size` are updated, and where `NI_RunlistDirty`, `NI_FileNameDirty`, and `NI_AttrList*` transition.

## `sources/bpf-next/fs/ntfs/iomap.c`
- Purpose: implements NTFS `iomap` read/write/seek/writeback hooks for resident and non-resident attributes, including delayed allocation, direct I/O zeroing, and writeback remapping.
- Important symbols: `ntfs_read_iomap_begin_resident()` returns `IOMAP_INLINE` using a temporary page copy of resident attribute data. `ntfs_read_iomap_begin_non_resident()` maps runlist extents to `IOMAP_MAPPED`, `IOMAP_HOLE`, `IOMAP_DELALLOC`, or `IOMAP_UNWRITTEN` based on LCN state and `initialized_size`. `ntfs_write_simple_iomap_begin_non_resident()` marks holes as `LCN_DELALLOC` in the runlist and may zero boundary clusters. `ntfs_write_da_iomap_begin_non_resident()` calls `ntfs_attr_map_cluster()` for allocation/writeback paths. Exported ops: `ntfs_read_iomap_ops`, `ntfs_write_iomap_ops`, `ntfs_seek_iomap_ops`, `ntfs_page_mkwrite_iomap_ops`, `ntfs_dio_iomap_ops`, `ntfs_writeback_ops`.
- Dependencies: uses iomap core, folio/page APIs, block-device zeroout, and many NTFS helpers from `attrib.h`, `mft.h`, `ntfs.h`, `iomap.h`.
- Integration role: this is the filesystem/data-path bridge between NTFS runlists/MFT attributes and generic buffered I/O, DIO, page faults (`mkwrite`), zero-range, and writeback.
- Risks: heavy lock interplay around `runlist.lock` and `mrec_lock`; several error exits manually unlock both, so maintenance risk is high. Correct handling of `initialized_size` is security-sensitive because stale disk contents must not leak. Resident-attribute paths allocate temporary pages and depend on `iomap_end` cleanup. `ntfs_iomap_valid()` only treats `LCN_DELALLOC` as valid for stale-cache detection.
- Study notes: pay attention to the NTFS-specific “single continuous unwritten region” model described in comments; it drives why seek and zero-range use different `need_unwritten` behavior.

## `sources/bpf-next/fs/ntfs/iomap.h`
- Purpose: small public header exporting NTFS iomap operation tables and the direct-I/O zeroing helper.
- Important symbols: externs for `ntfs_*_iomap_ops`, `ntfs_writeback_ops`, `ntfs_iomap_folio_ops`, and `ntfs_dio_zero_range()`.
- Dependencies: includes kernel `pagemap.h`/`iomap.h` and NTFS `volume.h`/`inode.h`.
- Integration role: shared declaration point for code that binds NTFS inode/address-space operations to iomap helpers.
- Risks: thin header, but any op-table mismatch here becomes link-time or runtime dispatch breakage.
- Study notes: read together with `iomap.c`; there is no extra policy here.

## `sources/bpf-next/fs/ntfs/layout.h`
- Purpose: master on-disk ABI description for NTFS: boot sector, MFT records, attributes, indexes, security structures, reparse points, quotas, flags, and magic constants.
- Important symbols/configuration: packed structures such as `struct ntfs_boot_sector`, `struct mft_record`, `struct attr_record`, `struct index_root`, `struct index_block`, `struct security_descriptor_relative`, `struct reparse_point`, `struct ea_attr`; system enums like `FILE_*`, `AT_*`, `COLLATION_*`, `MFT_RECORD_*`, `FILE_ATTR_*`, `VOLUME_*`; helper macros for file references (`MK_MREF`, `MREF_LE`, `MSEQNO_LE`) and record magic checks (`ntfs_is_*_record`).
- Dependencies: kernel endian/types/bitops/list support; this file is the schema layer other NTFS code depends on.
- Integration role: every parser, validator, allocator, index walker, security handler, and journal/logfile component uses these definitions to interpret disk bytes safely and consistently.
- Risks: ABI-sensitive and packed, so alignment/endian mistakes are fatal. Many enums are encoded as little-endian constants, which is convenient but easy to misuse in host-endian comparisons. Several structures are variable-length and require strict bounds checking by callers.
- Study notes: separate mental models for resident vs non-resident `attr_record`, base vs extent `mft_record`, and root vs allocation index layouts. The `static_assert`s show which fixed sizes are relied on explicitly.

## `sources/bpf-next/fs/ntfs/lcnalloc.c`
- Purpose: implements cluster allocation/freeing against the NTFS volume bitmap, including zone-aware placement, rollback on failure, and discard after free.
- Important symbols: `ntfs_cluster_alloc()` is the core allocator. It scans the LCN bitmap with MFT/data-zone policy, uses `max_empty_bit_range()` to find zero runs inside a mapped bitmap page, builds a `runlist_element` array, updates zone cursors (`mft_zone_pos`, `data1_zone_pos`, `data2_zone_pos`), and rolls back partial allocations via `ntfs_cluster_free_from_rl_nolock()`. `__ntfs_cluster_free()` frees clusters from a runlist slice and optionally issues discard.
- Dependencies: bitmap helpers, runlist helpers, NTFS volume state/flags, block discard APIs, folio/page-cache access.
- Integration role: storage-space manager for non-resident attributes and metadata growth; higher-level attribute expansion/mapping code depends on its runlist output and free-cluster accounting.
- Risks: very stateful control flow with multiple zones, passes, rollback, and bitmap-page lifetime management; easy place for leaks or accounting bugs. `dirty_clusters` interaction affects admission control. Allocation correctness depends on consistent bitmap/zone cursor updates and proper runlist terminator semantics (`LCN_ENOENT` vs `LCN_RL_NOT_MAPPED`).
- Study notes: understand the three search zones and why MFT-zone shrinking is the final fallback for data allocations. Also note the allocator opportunistically coalesces adjacent LCNs while building the returned runlist.

## `sources/bpf-next/fs/ntfs/lcnalloc.h`
- Purpose: public interface for NTFS cluster allocation/freeing plus small wrappers that apply locking/memalloc conventions.
- Important symbols: zone constants `MFT_ZONE` / `DATA_ZONE`; declarations for `ntfs_cluster_alloc()`, `__ntfs_cluster_free()`, `ntfs_cluster_free_from_rl_nolock()`. Inline wrappers `ntfs_cluster_free()` and `ntfs_cluster_free_from_rl()` provide the common call paths.
- Dependencies: `attrib.h` for runlist/search-context types and kernel memalloc helpers.
- Integration role: call boundary between attribute-management code and the LCN allocator/free logic.
- Risks: comments make lock preconditions explicit; callers that violate runlist or bitmap lock expectations can corrupt metadata. `ntfs_cluster_free_from_rl()` assumes caller already holds a stable runlist view.
- Study notes: use this header together with `lcnalloc.c` comments; the wrappers document intended calling conventions better than the implementation alone.

## `sources/bpf-next/fs/ntfs/logfile.c`
- Purpose: validates NTFS `$LogFile` restart pages and can forcibly empty the journal by overwriting its clusters with `0xff`.
- Important symbols: validation pipeline is `ntfs_check_restart_page_header()` -> `ntfs_check_restart_area()` -> `ntfs_check_log_client_array()` -> `ntfs_check_and_load_restart_page()` -> `ntfs_check_logfile()`. `ntfs_empty_logfile()` walks the runlist and writes an all-`0xff` cluster buffer through `ntfs_bdev_write()`.
- Dependencies: logfile layout definitions, attribute/runlist helpers, MST fixup (`post_read_mst_fixup()`), block device and page-cache APIs.
- Integration role: mount-time journal sanity check and cleanup path. It determines whether the NTFS volume log is acceptable and tracks `NVolLogFileEmpty`.
- Risks: restart-page validation is deliberately conservative and only supports log version 1.1. It inspects raw mapped pages before knowing host/page-size compatibility, so offset math is critical. `ntfs_empty_logfile()` runs during sensitive mount-time state and treats later I/O errors as volume corruption.
- Study notes: the code only checks restart pages, not full log-record replay. Cleanliness is inferred from restart-page state, not by replaying transactions.

## `sources/bpf-next/fs/ntfs/logfile.h`
- Purpose: defines the on-disk restart-page/restart-area/log-client structures and constants for NTFS `$LogFile`.
- Important symbols: `MaxLogFileSize`, `DefaultLogPageSize`, `MinLogRecordPages`; `struct restart_page_header`, `struct restart_area`, `struct log_client_record`; flags like `RESTART_VOLUME_IS_CLEAN`; sentinel `LOGFILE_NO_CLIENT`.
- Dependencies: includes `layout.h` for base NTFS types and endianness.
- Integration role: schema/API header consumed by `logfile.c` to validate and interpret journal metadata.
- Risks: offsets and lengths are mixed absolute/relative values with 8-byte alignment requirements; callers must validate before dereferencing variable substructures.
- Study notes: comments here are unusually informative and effectively describe the journal state model used by `logfile.c`.

## `sources/bpf-next/fs/ntfs/malloc.h`
- Purpose: tiny NTFS-specific memory-allocation wrapper layer choosing `kmalloc` vs `__vmalloc` and exposing NOFS helpers.
- Important symbols: `__ntfs_malloc()`, `ntfs_malloc_nofs()`, `ntfs_malloc_nofs_nofail()`, `ntfs_free()`.
- Dependencies: slab/vmalloc/highmem kernel allocators.
- Integration role: convenience API for filesystem code that wants page-rounded allocations under `GFP_NOFS`, avoiding reclaim recursion into filesystem paths.
- Risks: small allocations are rounded up to a full page, so waste is intentional. Large allocations only proceed if requested pages are below `totalram_pages()`, which is a simple guard rather than a strong availability check. `ntfs_malloc_nofs_nofail()` can sleep indefinitely.
- Study notes: `ntfs_free()` uses `kvfree()`, so callers can free either kmalloc- or vmalloc-backed buffers transparently.
