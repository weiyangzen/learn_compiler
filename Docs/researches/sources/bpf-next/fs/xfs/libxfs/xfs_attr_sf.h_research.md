# Research: sources/bpf-next/fs/xfs/libxfs/xfs_attr_sf.h

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_sf.h`
- Purpose: shortform xattr layout helpers for attributes stored inline in the inode attr fork.
- Important symbols/configuration:
  - `xfs_attr_sf_sort_t`: temporary sort record for hash-ordered attr listing.
  - `XFS_ATTR_SF_ENTSIZE_MAX`: 8-bit max representable combined name/value component length.
  - Inline helpers for sizing and walking variable-length shortform entries: `xfs_attr_sf_entsize_byname`, `xfs_attr_sf_entsize`, `xfs_attr_sf_firstentry`, `xfs_attr_sf_nextentry`, `xfs_attr_sf_endptr`.
- Dependencies:
  - Assumes shortform structs and endian helpers from other XFS headers.
  - Used by shortform logic in `xfs_attr.c` and `xfs_attr_leaf.c`.
- Integration role: this header provides the low-level layout math needed for inline add/remove/scan and for shortform-to-leaf conversion.
- Risks:
  - Entry lengths are encoded in `uint8_t`, so callers must reject larger names/values before encoding.
  - Pointer arithmetic over packed variable-sized records is central; corruption or bad size math would cascade quickly.
- Study notes:
  - This file is small but foundational: nearly all shortform code relies on these traversal and sizing primitives.
