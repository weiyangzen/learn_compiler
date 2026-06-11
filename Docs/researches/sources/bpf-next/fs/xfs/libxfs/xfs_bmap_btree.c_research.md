# Research: sources/bpf-next/fs/xfs/libxfs/xfs_bmap_btree.c

Source group: `group-003685-29732c5ee44e`
Grouped report: `Docs/researches/groups/group-003685-29732c5ee44e_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_bmap_btree.c`
Implementation of the inode block-mapping btree (bmbt): record packing/unpacking, root conversion between on-disk inode format and in-memory block form, cursor operations, verifier/buffer ops, root resizing, staged-tree commit, owner change, and cache initialization.

Important symbols and behavior:
- Record codecs: `xfs_bmbt_disk_get_all`, `xfs_bmbt_disk_get_blockcount`, `xfs_bmbt_disk_get_startoff`, `xfs_bmbt_disk_set_all`. These encode/decode the packed two-word extent representation and unwritten flag bit.
- Root conversion: `xfs_bmdr_to_bmbt`, `xfs_bmbt_to_bmdr`.
- Cursor/btree ops wiring: `xfs_bmbt_init_cursor` plus the `xfs_bmbt_ops` table, which binds allocation/free hooks, key/record comparators, record synthesis, ordering checks, root reallocation, and verifier ops into generic `xfs_btree`.
- Allocation/free hooks: `xfs_bmbt_alloc_block`, `xfs_bmbt_free_block` allocate metadata blocks via AG allocator and update inode/quota accounting.
- Root resizing: `xfs_bmap_broot_realloc` and helper `xfs_bmbt_move_ptrs` manage the inode-resident root’s variable-size memory layout.
- Verifiers: `xfs_bmbt_verify`, `xfs_bmbt_read_verify`, `xfs_bmbt_write_verify`, `xfs_bmbt_buf_ops`.
- Lifecycle/cache: `xfs_bmbt_init_cur_cache`, `xfs_bmbt_destroy_cur_cache`.

Dependencies and integration:
- Built directly on generic btree framework and buffer verifiers.
- Consumed by `xfs_bmap.c` for all on-disk extent-tree operations and by staging/rebuild paths through `xfs_bmbt_commit_staged_btree`.
- Owner/rmap-aware allocation hooks tie bmbt metadata blocks into reverse-mapping and quota systems.

Risks and invariants:
- Packed record bitfields are correctness-critical; off-by-one or mask mistakes would corrupt file offsets, startblocks, or unwritten state.
- `xfs_bmbt_key_addr` uses `sizeof(struct xfs_bmbt_key *)` in pointer arithmetic, which is unusual-looking and worth scrutiny during review because nearby code uses record/object sizes, not pointer sizes.
- Root reallocation must preserve the split layout of keys and pointers inside inode memory; mis-sizing would corrupt the in-inode btree root.
- Verifiers only know generic structural bounds and not full fork-specific semantics; higher layers still validate extent semantics.

Study notes:
- Read `xfs_bmbt_ops` as the contract between mapping code and generic btree code.
- The on-disk/in-core root conversion helpers are essential to understanding why inode roots are handled differently from leaf/node blocks.
