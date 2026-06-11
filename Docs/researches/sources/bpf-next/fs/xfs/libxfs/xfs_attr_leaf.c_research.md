# Research: sources/bpf-next/fs/xfs/libxfs/xfs_attr_leaf.c

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_leaf.c`
- Purpose: implementation of shortform conversion, leaf-block storage, leaf verification, leaf add/remove/lookup/getvalue, split/rebalance/unbalance, and incomplete-flag management.
- Important symbols/configuration:
  - On-disk/in-core header conversion: `xfs_attr3_leaf_hdr_from_disk`, `xfs_attr3_leaf_hdr_to_disk`.
  - Verifiers and buf ops: `xfs_attr3_leaf_verify`, `xfs_attr3_leaf_header_check`, `xfs_attr3_leaf_buf_ops`.
  - Namespace/value matching: `xfs_attr_match`, `xfs_attr_copy_value`.
  - Shortform helpers: `xfs_attr_shortform_create`, `xfs_attr_sf_findname`, `xfs_attr_shortform_replace`, `xfs_attr_shortform_add`, `xfs_attr_sf_removename`, `xfs_attr_shortform_getvalue`, `xfs_attr_shortform_to_leaf`, `xfs_attr3_leaf_to_shortform`.
  - Leaf-tree transitions: `xfs_attr3_leaf_to_node`, `xfs_attr3_leaf_split`, `xfs_attr3_leaf_toosmall`, `xfs_attr3_leaf_unbalance`.
  - Core leaf ops: `xfs_attr3_leaf_lookup_int`, `xfs_attr3_leaf_add`, `xfs_attr3_leaf_remove`, `xfs_attr3_leaf_getvalue`.
  - Incomplete-bit transitions: `xfs_attr3_leaf_setflag`, `xfs_attr3_leaf_clearflag`, `xfs_attr3_leaf_flipflags`.
- Dependencies:
  - Heavy use of da-btree state/path helpers, transaction buffer logging, mount geometry, inode fork resizing, remote-value I/O, and parent-pointer semantics.
  - Uses CRC/v5 metadata support for leaf headers and owner/UUID checks.
- Integration role: this is the storage-engine layer for inline/leaf xattrs and the leaf half of the attr btree. `xfs_attr.c` uses it for format-specific operations; da-btree code uses split/join support.
- Risks:
  - 64KiB blocksize support is subtle: `firstused` is 32-bit in-core but 16-bit on disk, with `XFS_ATTR3_LEAF_NULLOFF` as a sentinel.
  - `xfs_attr3_leaf_lookup_int` must cope with duplicate hash values and corruption; a wrong `args->index` propagates into insert/remove logic.
  - Comments marked `GROT` show known rough edges, especially around dropping incomplete entries and format-detection ambiguity.
  - Several operations depend on compaction/freemap correctness; verifier coverage helps, but rebalance/move logic is intricate.
- Study notes:
  - The add/remove path is easiest to follow if you separately track three regions: header, sorted entry array, and backward-growing name/value area.
  - `xfs_attr_shortform_bytesfit` is the critical bridge between inode literal-area constraints and attr format conversion.
