# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rtrefcount_btree.c

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtrefcount_btree.c`
Purpose: implements the realtime refcount btree, an inode-rooted analogue of the data-device refcount btree for shared/COW tracking on realtime extents.

Important symbols/configuration:
- `xfs_rtrefcountbt_ops` defines the btree implementation: inode-rooted, CRC-protected blocks, sickness mask `XFS_SICK_RG_REFCNTBT`, custom root realloc, key/record comparators, and block alloc/free via metafile helpers.
- `xfs_rtrefcountbt_init_cursor` binds a cursor to `rtg_refcount(rtg)` and the RT group.
- `xfs_rtrefcountbt_compute_maxlevels`, `xfs_rtrefcountbt_calc_reserves`, `xfs_rtrefcountbt_calc_size` derive mount-wide sizing and reservation bounds.
- `xfs_iformat_rtrefcount`, `xfs_iflush_rtrefcount`, `xfs_rtrefcountbt_from_disk`, `xfs_rtrefcountbt_to_disk` convert between on-disk dinode-root format and in-memory generic btree root format.
- `xfs_rtrefcountbt_create` initializes an empty metadata-btree inode fork.

Dependencies/integration:
- Uses generic btree staging, inode-fork, and metadata block allocators (`xfs_btree_alloc_cursor`, `xfs_broot_realloc`, `xfs_btree_alloc_metafile_block`).
- Feature gated by reflink semantics: verification rejects filesystems without reflink, and `compute_maxlevels` disables itself without `xfs_has_rtreflink`.
- Integration with RT groups is via `rtg_refcount(rtg)` inode, group hold/release, and `i_projid = rgno`.

Risks:
- Root block resizing is delicate because pointer arrays are not adjacent to the header; `xfs_rtrefcountbt_move_ptrs` must preserve layout during realloc/shrink.
- Maxlevel sizing mixes data-device capacity and per-RT-group extent count; bad mount geometry propagates into reservation and verifier limits.
- `xfs_iformat_rtrefcount` explicitly tolerates growfs-created pre-RT-volume inodes by checking reflink rather than a stricter RT-refcount predicate.

Study notes:
- Compared to normal refcountbt, the main design change is storage: root and interior blocks are owned by a metafile inode rather than AG space.
- Record keys encode both startblock and refcount domain via `xfs_refcount_encode_startblock`.
