# Research: sources/bpf-next/fs/f2fs/node.h

Source group: `group-003580-e384b68b06ae`
Grouped report: `Docs/researches/groups/group-003580-e384b68b06ae_research.md`

## `sources/bpf-next/fs/f2fs/node.h`

Purpose: defines node/NAT/free-nid constants, data structures, flag helpers, node footer accessors, NAT address calculations, and inline utilities shared across F2FS node-management code.

Important symbols/configuration:
- Addressing macros: `START_NID()`, `NAT_BLOCK_OFFSET()`, `current_nat_addr()`, `next_nat_addr()`.
- Cache/tuning constants: `FREE_NID_PAGES`, `MAX_FREE_NIDS`, `MAX_RA_NODE`, `DEF_RAM_THRESHOLD`, `DEF_DIRTY_NAT_RATIO_THRESHOLD`, `DEF_NAT_CACHE_THRESHOLD`, `DEF_RF_NODE_BLOCKS`, `NAT_VEC_SIZE`.
- `struct node_info`, `struct nat_entry`, `struct nat_entry_set`, `struct free_nid`.
- NAT flags enum: `IS_CHECKPOINTED`, `HAS_FSYNCED_INODE`, `HAS_LAST_FSYNC`, `IS_DIRTY`, `IS_PREALLOC`.
- Footer accessors and mutators: `ino_of_node()`, `nid_of_node()`, `ofs_of_node()`, `cpver_of_node()`, `next_blkaddr_of_node()`, `fill_node_footer()`, `fill_node_footer_blkaddr()`, `copy_node_footer()`.
- Node-type helpers: `IS_DNODE()`, `set_nid()`, `get_nid()`, `is_cold_node()`, `is_fsync_dnode()`, `is_dent_dnode()`, `set_dentry_mark()`, `set_fsync_mark()`.

Dependencies:
- Requires F2FS on-disk structures such as `struct f2fs_node`, `struct f2fs_nat_entry`, checkpoint bits, and many core macros from `f2fs.h`.
- Some helpers depend on `CONFIG_F2FS_CHECK_FS` for bitmap mirroring and inode checksum updates.

Integration role:
- Shared ABI-like internal contract for all node/NAT code.
- Encodes the logical node tree layout used by traversal, truncation, recovery, and fsck-compatible footer interpretation.

Risks:
- `IS_DNODE()` and node offset numbering encode filesystem layout assumptions; any mismatch with on-disk format would corrupt traversal/recovery.
- `fill_node_footer()` preserves some old flag bits while rewriting offset/nid/ino; callers must choose `reset` correctly.
- `set_nid()` waits for writeback and dirties the folio; it is not a trivial setter.

Study notes:
- This header is the quickest way to understand F2FS’s inode/direct/indirect/double-indirect node numbering scheme.
- The footer flag bits are central to recovery (`FSYNC`, `DENT`, coldness) and to writeback behavior.
