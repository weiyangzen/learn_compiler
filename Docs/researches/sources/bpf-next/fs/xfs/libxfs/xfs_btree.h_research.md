# Research: sources/bpf-next/fs/xfs/libxfs/xfs_btree.h

Source group: `group-003686-5f9f59ac0b4c`
Grouped report: `Docs/researches/groups/group-003686-5f9f59ac0b4c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_btree.h`
- Purpose: public contract for the generic btree engine. It defines on-disk wrapper unions, the callback interface, cursor layout, feature flags, inline helpers, and exported APIs.
- Important symbols:
  - Core types: `union xfs_btree_ptr`, `union xfs_btree_key`, `union xfs_btree_rec`, `union xfs_btree_irec`.
  - Callback vtable: `struct xfs_btree_ops`.
  - Cursor state: `struct xfs_btree_cur`, `struct xfs_btree_level`, `xfs_btree_cur_sizeof`.
  - Flags: `XFS_BTREE_STAGING`, `XFS_BTREE_BMBT_WASDEL`, `XFS_BTREE_BMBT_INVALID_OWNER`, `XFS_BTREE_ALLOCBT_ACTIVE`, `XFS_BTGEO_OVERLAPPING`, `XFS_BTGEO_IROOT_RECORDS`.
  - Helper API: `xfs_btree_keycmp_*`, masked compare helpers, `xfs_btree_at_iroot`, `xfs_btree_islastblock`, `xbtree_key_contig`.
- Dependencies/configuration:
  - Pulls in many record/key struct variants from other XFS formats; the union layout is the compatibility seam between generic and type-specific code.
  - `CONFIG_XFS_BTREE_IN_MEM` affects memory-btree declarations via `xfs_btree_mem.h`, though this header stays generic.
- Integration role:
  - Every specific btree implementation must fill a coherent `xfs_btree_ops`.
  - The cursor packs per-type state in unions for inode, AG, and in-memory trees, so this header defines the runtime object model for all tree operations.
- Risks:
  - `ptr_len`, `key_len`, and `rec_len` must match actual on-disk/in-memory formats or every address calculation becomes unsafe.
  - `cmp_two_keys`, `keys_inorder`, `recs_inorder`, and `keys_contiguous` must agree semantically; mismatches would break lookup, range query, or packing checks.
  - `bc_levels[]` is a flexible array and must be sized from `bc_maxlevels`.
- Study notes:
  - Treat `struct xfs_btree_ops` as the main extension point.
  - The inline compare helpers make it easier to read `xfs_btree.c`; they are thin wrappers over `cmp_two_keys`.
