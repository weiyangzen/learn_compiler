# Research: sources/bpf-next/fs/ntfs/mft.c

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/mft.c`
Purpose: core MFT record lifecycle for the NTFS driver: validate records, map/unmap record buffers from folios, allocate/free MFT entries, grow `$MFT`/`$MFT/$BITMAP`, mirror writes to `$MFTMirr`, and implement `$MFT` writeback.

Important symbols:
- `ntfs_mft_record_check()` validates `FILE` magic, USA/fixup bounds, allocation/in-use sizes, and attribute alignment.
- `map_mft_record_folio()`, `map_mft_record()`, `unmap_mft_record()`, `map_extent_mft_record()` manage cached `ni->mrec` copies plus pinned folios.
- `write_mft_record_nolock()`, `ntfs_sync_mft_mirror()`, `ntfs_write_mft_block()`, `ntfs_mft_writepages()` handle record and folio writeback through `bio`.
- `ntfs_mft_bitmap_find_and_alloc_free_rec_nolock()`, `ntfs_mft_bitmap_extend_*()`, `ntfs_mft_data_extend_allocation_nolock()`, `ntfs_mft_record_alloc()`, `ntfs_mft_record_free()` implement allocator/grower logic.
- `ntfs_mft_record_layout()` and `ntfs_mft_record_format()` build empty on-disk records with proper USA and terminator attribute.

Dependencies/configuration:
- Uses Linux MM/writeback APIs: `folio`, `read_mapping_folio()`, `iomap_dirty_folio()`, `bio_alloc()/submit_bio()`, inode dirty state.
- Depends heavily on NTFS helpers/macros from `ntfs.h`, MST helpers from `mst.c`, runlist/cluster allocation code, attribute search/update helpers, and `ntfs_inode` state bits/locks.

Integration role:
- This is the metadata hot path. Directory creation/deletion, attribute growth, extent management, and inode writeback all rely on these routines.
- It bridges page cache folios, runlists, raw sectors, and NTFS-specific record semantics.

Risks:
- Locking/refcount complexity is high: `mrec_lock`, `extent_lock`, runlist locks, `mftbmp_lock`, `lcnbmp_lock`, folio locks, and `ni->count` interact in many paths.
- Error recovery tries to rollback partially updated bitmap/runlist/attribute-record state; several comments explicitly acknowledge possible “inconsistent metadata” on rollback failure.
- Asynchronous bio completion relies on extra folio refs in some paths but not all; this is subtle and easy to regress.
- `unmap_mft_record()` currently only decrements count and warns on missing folio in the visible code; the actual folio/free teardown is not present here, so lifecycle study should include other files.
- `ntfs_may_write_mft_record()` has a suspicious extent-base lookup path using `find_inode_nowait(sb, mft_no, ...)` after setting `na.mft_no = MREF_LE(m->base_mft_record)`; worth verifying against intended base-inode lookup.

Study notes:
- Follow the allocation path starting at `ntfs_mft_record_alloc()`: bitmap bit -> extend bitmap if needed -> extend/format `$MFT` -> mark record in use -> attach extent or initialize base inode buffer.
- Follow writeback through `write_mft_record_nolock()` and `ntfs_write_mft_block()` to understand when MST fixups are applied and when `$MFTMirr` is synchronized.
