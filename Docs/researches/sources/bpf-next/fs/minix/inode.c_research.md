# Research: sources/bpf-next/fs/minix/inode.c

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/minix/inode.c`
- Purpose: core Minix filesystem superblock/inode glue for mount, remount, inode cache lifecycle, inode read/writeback, address-space ops, and filesystem registration.
- Important symbols:
  - `minix_fill_super()` parses V1/V2/V3 on-disk superblocks, validates layout with `minix_check_superblock()`, loads inode/zmap bitmaps, installs `minix_sops`, and creates the root dentry.
  - `minix_reconfigure()` handles read-only/read-write remount state transitions via `MINIX_VALID_FS` / `MINIX_ERROR_FS`.
  - `minix_iget()`, `V1_minix_iget()`, `V2_minix_iget()` populate VFS inodes from raw Minix inode formats.
  - `minix_write_inode()`, `V1_minix_update_inode()`, `V2_minix_update_inode()` serialize inode state back to disk.
  - `minix_aops` wires Minix into generic block helpers: `block_read_full_folio`, `mpage_writepages`, `generic_write_end`, `generic_block_bmap`.
- Dependencies/integration:
  - Relies on external Minix helpers from `minix.h` such as `minix_new_block`, `minix_truncate`, `minix_V1_raw_inode`, `V1_minix_get_block`, directory/file ops, and bitmap counting/freeing helpers.
  - Uses generic VFS/block-layer infrastructure heavily: `get_tree_bdev`, `d_make_root`, `block_write_begin`, `mpage_writepages`, `sync_dirty_buffer`, `kill_block_super`.
- Risks/edge cases:
  - `minix_check_superblock()` explicitly rejects nonzero `s_log_zone_size`; zone size must match block size in this implementation.
  - `minix_getattr()` ignores the incoming `idmap` and calls `generic_fillattr(&nop_mnt_idmap, ...)`, so this code path is not idmap-aware.
  - `minix_set_inode()` marks unknown inode modes as bad inodes after a debug printk, so on-disk corruption surfaces late at inode instantiation.
  - V1 size limits are guarded by `s_maxbytes` vs block-mapping depth; V2/V3 rely on larger indirect capacity.
- Study notes:
  - V3 detection is special-cased by reading a magic at offset 24 and then switching blocksize to `m3s->s_blocksize`.
  - Metadata buffer tracking uses `mapping_metadata_bhs` (`mmb_*` helpers) to flush/invalidate indirect metadata associated with an inode.
