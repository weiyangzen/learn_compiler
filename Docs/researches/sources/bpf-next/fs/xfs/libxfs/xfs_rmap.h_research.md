# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rmap.h

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rmap.h`
- Purpose: public API, packing helpers, owner-info helpers, intent definitions, query interfaces, and hook declarations for reverse mapping.
- Important symbols: `xfs_rmap_ino_owner`, `xfs_rmap_ino_bmbt_owner`, `xfs_rmap_irec_offset_{pack,unpack}`, `xfs_owner_info_{pack,unpack}`, `enum xfs_rmap_intent_type`, `struct xfs_rmap_intent`, `struct xfs_rmap_matches`, constant owner infos such as `XFS_RMAP_OINFO_REFC` and `XFS_RMAP_OINFO_COW`.
- Key configuration/invariants: the packed offset field stores logical offset plus attribute/bmbt/unwritten flag bits; owner-info helpers intentionally do not encode unwritten state, which is passed separately through operation APIs.
- Dependencies: shared XFS owner/rmap types, btree cursors, perag/rtgroup types, optional live hooks.
- Integration role: defines the external contract used by file-mapping, refcount, and repair code to express rmap updates and queries.
- Risks: mixing packed offset bits with real offset values is error-prone; `xfs_rmap_should_skip_owner_update` treats `XFS_RMAP_OWN_NULL` as a control sentinel, not a real owner.
- Study notes: the helper layer here explains most of the strange comparisons in `xfs_rmap.c`; keep track of which bits are part of the rmap key and which are mere record attributes.
