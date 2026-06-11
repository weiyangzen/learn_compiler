# Research: sources/bpf-next/fs/ntfs/mft.h

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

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
