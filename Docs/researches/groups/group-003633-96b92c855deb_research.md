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

## `sources/bpf-next/fs/ntfs/mft.h`
Purpose: public interface for MFT record mapping, dirtiness, allocation/free, and writeback.

Important symbols:
- `map_mft_record()`, `unmap_mft_record()`, `map_extent_mft_record()`.
- `mark_mft_record_dirty()` wraps `NInoTestSetDirty()` and calls `__mark_mft_record_dirty()` only on first dirtying.
- `write_mft_record()` is the folio-locking wrapper around `write_mft_record_nolock()`.
- Declares `ntfs_sync_mft_mirror()`, `ntfs_mft_record_alloc()`, `ntfs_mft_record_free()`, `ntfs_mft_record_check()`, `ntfs_mft_writepages()`.

Dependencies:
- Includes `inode.h`; relies on `ntfs_inode`, `mft_record`, `folio`, `writeback_control`.

Integration role:
- Central header consumed by metadata-manipulating code such as directory operations and attribute logic.

Risks/study notes:
- The dirty-bit model is inode-centric, not direct-folio-centric: callers modifying `ni->mrec` must remember `mark_mft_record_dirty()`.
- `write_mft_record()` only locks `ni->folio`; callers must ensure `ni->mrec` and `folio` remain coherent.

## `sources/bpf-next/fs/ntfs/mst.c`
Purpose: implements Multi Sector Transfer protection fixup/unfixup for NTFS records.

Important symbols:
- `post_read_mst_fixup()` validates sector trailers against the update-sequence number and restores original trailer words; on mismatch it overwrites in-memory magic with `BAAD`.
- `pre_write_mst_fixup()` increments USN, saves sector trailer words into the USA, and stamps the USN into each sector trailer before writeout.
- `post_write_mst_fixup()` restores original sector trailers after a protected write path.

Dependencies:
- Uses NTFS record layout definitions/macros from `ntfs.h`, including `NTFS_BLOCK_SIZE`, record magic helpers, and MFT structures.

Integration role:
- Mandatory on-disk record integrity layer for MFT and other MST-protected metadata; `mft.c` calls it when reading/writing MFT records.

Risks:
- `post_read_mst_fixup()` treats invalid/missing USA as “not protected” and returns success, which is permissive by design but easy to misread.
- Logging exposes record details on corruption; useful for diagnosis, but it means malformed metadata reaches rate-limited error paths frequently if media is bad.

Study notes:
- Track the sequence `copy from folio -> post_read_mst_fixup()` on read and `memcpy back -> pre_write_mst_fixup()` on write; the in-memory working copy is generally un-fixed-up.

## `sources/bpf-next/fs/ntfs/namei.c`
Purpose: directory inode operations: lookup, create, unlink, mkdir/rmdir, link, rename, symlink, mknod, and NFS export parent lookup.

Important symbols:
- Name validation: `ntfs_check_bad_char()`, `ntfs_check_bad_windows_name()`.
- Lookup flow: `ntfs_lookup()` handles exact/case-insensitive/DOS-name cases and resolves aliases via `d_add_ci()`.
- Creation/deletion/linking: `__ntfs_create()`, `ntfs_delete()`, `__ntfs_link()`.
- VFS entry points: `ntfs_create`, `ntfs_unlink`, `ntfs_mkdir`, `ntfs_rmdir`, `ntfs_rename`, `ntfs_symlink`, `ntfs_mknod`, `ntfs_link`.
- Export support: `ntfs_get_parent()`, `ntfs_fh_to_dentry()`, `ntfs_fh_to_parent()`.

Dependencies:
- Pulls in index, reparse, object ID, EA, timestamp, ACL/exportfs, and MFT mapping/allocation helpers.
- Relies on `ntfs_attr_add/remove/lookup`, `ntfs_index_add_filename/remove`, `ntfs_iget`, and VFS inode/dentry APIs.

Integration role:
- This is the user-visible namespace layer. It assembles NTFS attributes (`STANDARD_INFORMATION`, `FILE_NAME`, `DATA`, `INDEX_ROOT`, security descriptor, reparse/EA data) into filesystem objects and keeps directory indexes and MFT link counts synchronized.

Risks:
- Error unwinding in `__ntfs_create()` is intricate: SD/data/reparse/index/MFT allocation rollback spans multiple metadata objects.
- Lock ordering is important and encoded with nested lock classes; rename/delete paths coordinate multiple `mrec_lock`s and may interact with writeback/state bits like `I_CREATING`.
- `ntfs_link()` frees `uname` with `kfree()` while other conversion call sites release similar buffers with `kmem_cache_free(ntfs_name_cache, ...)`; this asymmetry is worth verifying.
- `ntfs_delete()` has DOS/WIN32 multi-name removal logic that depends on repeated attribute scans; correctness depends on namespace ordering and directory match checks.

Study notes:
- For create path study: `__ntfs_create()` is the key orchestration point.
- For delete/rename semantics, read `ntfs_delete()` together with `ntfs_index_remove()` and MFT link count updates.
- The code explicitly supports WSL symlinks/special files through reparse points plus EAs.

## `sources/bpf-next/fs/ntfs/ntfs.h`
Purpose: umbrella NTFS driver header with core constants, unit-conversion helpers, exported operation tables, and function declarations.

Important symbols/configuration:
- Geometry/record macros: `NTFS_MFT_NR_TO_PIDX`, `NTFS_MFT_NR_TO_POFS`, `NTFS_B_TO_CLU`, `NTFS_CLU_TO_B`, `NTFS_B_TO_SECTOR`.
- Constants: `NTFS_BLOCK_SIZE`, `NTFS_MAX_NAME_LEN`, `STANDARD_COMPRESSION_UNIT`, `MAX_COMPRESSION_CLUSTER_SIZE`.
- Inline helpers for bytes/clusters/folios/sectors.
- Extern declarations for slab caches, ops tables, MST helpers, Unicode conversion, block I/O, volume flag functions.

Dependencies:
- Includes `volume.h`, `layout.h`, `inode.h`, plus core kernel headers.

Integration role:
- Shared vocabulary for nearly all NTFS source files; many call sites use both macro and inline versions of geometry conversions.

Risks/study notes:
- There is duplication between macro and inline conversion helpers; keep semantics aligned when auditing changes.
- `NTFS_B_TO_SECTOR` shifts by `sb->s_blocksize_bits`, so sector math here is really block-device logical block math, not always 512-byte sectors.

## `sources/bpf-next/fs/ntfs/object_id.c`
Purpose: `$Extend/$ObjId` index maintenance for removing object ID index entries when an inode loses its object ID.

Important symbols:
- Local packed structs: `object_id_index_key`, `object_id_index_data`, `object_id_index`.
- `open_object_id_index()` resolves `$Extend/$ObjId` and opens its index context using `objid_index_name`.
- `remove_object_id_index()` reads the object ID attribute payload and removes the matching index entry.
- `ntfs_delete_object_id_index()` is the exported entry point used by delete paths.

Dependencies:
- Uses directory lookup via `ntfs_lookup_inode_by_name()`, `ntfs_iget()`, index context APIs, and attribute inode access with `ntfs_attr_iget()`/`ntfs_inode_attr_pread()`.

Integration role:
- Called from deletion paths in `namei.c` to keep `$ObjId` index synchronized with attribute removal / inode teardown.

Risks:
- `remove_object_id_index()` returns `-ENODATA` for short reads or zero `data_size`; callers need to decide whether that is fatal or equivalent to “nothing to do”.
- `open_object_id_index()` returns `NULL` on many failures without distinguishing cause.

Study notes:
- The file only covers deletion/unindexing, not creation/update of object IDs.
- Index dirtiness is explicit: `ntfs_index_entry_mark_dirty(xo)` and `mark_mft_record_dirty(xoni)`.

## `sources/bpf-next/fs/ntfs/object_id.h`
Purpose: small public header for object ID index support.

Important symbols:
- `objid_index_name[]`.
- `ntfs_delete_object_id_index()`.

Integration role:
- Included where unlink/delete flows need to remove `$ObjId` entries.

Study notes:
- No creation/update API is exposed here in the visible subset.

## `sources/bpf-next/fs/ntfs/quota.c`
Purpose: mark NTFS quotas as out-of-date by editing the quota defaults index entry in `$Quota`.

Important symbols:
- `ntfs_mark_quotas_out_of_date()` opens the quota index, looks up `QUOTA_DEFAULTS_ID`, validates `quota_control_entry`, and sets `QUOTA_FLAG_OUT_OF_DATE` when needed.
- Uses volume flag `NVolSetQuotaOutOfDate(vol)` to avoid repeating work.

Dependencies:
- Index APIs from `index.h`, quota on-disk structs/constants from `quota.h`, debug/error helpers, and volume fields `quota_ino` / `quota_q_ino`.

Integration role:
- Administrative metadata maintenance, likely used on mount/remount or when write activity invalidates quota accounting.

Risks:
- Function returns `bool`, so specific failure reasons are collapsed.
- It only marks state dirty via index entry update; surrounding code must ensure eventual flush.

Study notes:
- Read together with quota structure definitions elsewhere; this file only handles the defaults entry path.

## `sources/bpf-next/fs/ntfs/quota.h`
Purpose: header for quota out-of-date marking.

Important symbols:
- `ntfs_mark_quotas_out_of_date()`.

Integration role:
- Thin interface for callers needing quota invalidation.

## `sources/bpf-next/fs/ntfs/reparse.c`
Purpose: NTFS reparse-point handling, including validation, index maintenance for `$Extend/$Reparse`, and WSL symlink/special-file support.

Important symbols:
- Validation helpers: `ntfs_is_valid_reparse_buffer()`, `valid_reparse_data()`, `ntfs_reparse_tag_mode()`.
- Read-side helpers: `ntfs_make_symlink()`, `ntfs_reparse_tag_dt_types()`.
- Index helpers: `open_reparse_index()`, `set_reparse_index()`, `remove_reparse_index()`, `update_reparse_data()`, `ntfs_delete_reparse_index()`.
- Write helpers: `ntfs_set_ntfs_reparse_data()`, `ntfs_reparse_set_wsl_symlink()`, `ntfs_reparse_set_wsl_not_symlink()`.

Dependencies:
- Uses attribute I/O, index APIs, directory lookup of `$Extend/$Reparse`, MFT dirtiness helpers, and NTFS reparse-point layout definitions.

Integration role:
- Supports creation and deletion of WSL-compatible symlinks, sockets, FIFOs, char/block devices from `namei.c`.
- Maintains the `$Reparse` index so filesystem metadata stays discoverable by tag+file reference.

Risks:
- `ntfs_reparse_tag_dt_types()` returns `PTR_ERR(vi)` even though its return type is `unsigned int`; negative errno values can wrap into large unsigned values.
- `ntfs_set_ntfs_reparse_data()` marks `xrni` dirty after `out:` even if `xrni` was never initialized because `open_reparse_index()` failed; visible control flow suggests this needs scrutiny.
- Validation is intentionally narrow for supported WSL tags; other reparse tags may be rejected even if structurally valid.

Study notes:
- Reparse support here is Linux/WSL-oriented, not generic Windows reparse processing.
- Data attribute and index entry updates are coupled; failures can leave the attribute removed or unindexed, with explicit corruption warnings.

## `sources/bpf-next/fs/ntfs/reparse.h`
Purpose: public interface for reparse-point support.

Important symbols:
- `reparse_index_name[]`.
- `ntfs_make_symlink()`, `ntfs_reparse_tag_dt_types()`, `ntfs_reparse_set_wsl_symlink()`, `ntfs_reparse_set_wsl_not_symlink()`, `ntfs_delete_reparse_index()`, `ntfs_remove_ntfs_reparse_data()`.

Risks/study notes:
- `ntfs_remove_ntfs_reparse_data()` is declared here but not defined in the provided subset; verify external implementation before tracing callers.

## `sources/bpf-next/fs/ntfs/runlist.c`
Purpose: in-memory runlist manipulation plus mapping-pairs decompression/building for non-resident NTFS attributes.

Important symbols:
- Memory helpers: `ntfs_rl_realloc()`, `ntfs_rl_realloc_nofail()`, `ntfs_rl_mm()`, `ntfs_rl_mc()`.
- Merge machinery: `ntfs_runlists_merge()` with helpers `ntfs_rl_append/insert/replace/split()` and mergeability checks.
- Mapping-pairs conversion: `ntfs_mapping_pairs_decompress()`, `ntfs_get_size_for_mapping_pairs()`, `ntfs_mapping_pairs_build()`.
- Query/update helpers: `ntfs_rl_vcn_to_lcn()`, `ntfs_rl_find_vcn_nolock()`, `ntfs_rl_truncate_nolock()`, `ntfs_rl_sparse()`, `ntfs_rl_get_compressed_size()`.
- Range-edit helpers: `ntfs_rl_insert_range()`, `ntfs_rl_punch_hole()`, `ntfs_rl_collapse_range()`.

Dependencies:
- Uses `ntfs.h`, `attrib.h`, `overflow.h`, and runlist constants from `runlist.h`.

Integration role:
- This is the translation layer between on-disk mapping pairs and the in-memory VCN→LCN map used by attribute I/O, MFT growth, sparse/compressed handling, and cluster allocation.

Risks:
- Merge/split logic is subtle and shape-dependent; incorrect VCN/LCN continuity handling will silently corrupt mappings.
- Multiple paths distinguish `LCN_HOLE`, `LCN_DELALLOC`, `LCN_RL_NOT_MAPPED`, and `LCN_ENOENT`; these sentinels drive both I/O and serialization behavior.
- Mapping-pair parsing defends against overflow and malformed metadata, but this is still a high-risk parser for attacker-controlled disk state.
- Several functions free and replace runlist buffers on success; callers must not retain stale element pointers across operations.

Study notes:
- Start with sentinel semantics from `runlist.h`, then read `ntfs_mapping_pairs_decompress()` and `ntfs_mapping_pairs_build()` as inverses.
- `ntfs_runlists_merge()` is the key composition routine used when new extents are mapped or allocated.

## `sources/bpf-next/fs/ntfs/runlist.h`
Purpose: runlist data model and exported APIs.

Important symbols/configuration:
- `struct runlist_element { vcn, lcn, length }`.
- `struct runlist { rl, lock, count, rl_hint }`.
- Sentinel LCN values: `LCN_DELALLOC=-1`, `LCN_HOLE=-2`, `LCN_RL_NOT_MAPPED=-3`, `LCN_ENOENT=-4`, plus error-like sentinels.
- API declarations for merge, mapping-pair conversion, truncation, sparse/compressed queries, and range edits.
- `ntfs_init_runlist()` initializes semaphore/count/hint.

Integration role:
- Shared contract for all non-resident attribute mapping code.

Study notes:
- The sentinel ordering matters: many call sites test ranges such as `lcn >= LCN_HOLE` or `< LCN_HOLE`.
- `rl_hint` exists but is unused in the visible implementation here; look elsewhere for cache usage.
