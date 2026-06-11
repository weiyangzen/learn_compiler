# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rtrmap_btree.h

Source group: `group-003692-0008491b4436`
Grouped report: `Docs/researches/groups/group-003692-0008491b4436_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtrmap_btree.h`
Purpose: declares RT rmap btree APIs and the block/root layout helpers for incore and on-disk RT rmap nodes.

Important symbols/configuration:
- `XFS_RTRMAP_BLOCK_LEN` selects CRC long-block header sizing.
- Address helpers expose overlapping-key layout: `xfs_rtrmap_key_addr` and `xfs_rtrmap_high_key_addr` reflect two keys per pointer.
- `xfs_rtrmap_broot_space_calc` / `xfs_rtrmap_droot_space_calc` size root blocks based on level and record count.
- Public APIs include cursor creation, staged-tree commit, format/flush, reserve sizing, memory-btree helpers, RTSB initialization, and `xfs_rtrmap_highest_rgbno`.

Dependencies/integration:
- Consumed by mount code to compute `m_rtrmap_mxr/mnr`, by RT-group metadata creation, and by transaction reservation sizing for realtime allocation/free/rmap-update paths.
- Memory-btree prototypes tie into `xfbtree` support when enabled.

Risks:
- Because the tree is overlapping, key and pointer address calculations differ from non-overlapping btree formats; misuse of generic helpers would corrupt layout.
- `xfs_rtrmapbt_stage_cursor` is declared here but its implementation is outside the provided subset.

Study notes:
- This header is the precise structural contract for RT rmap root storage.
- The presence of both on-disk and in-memory APIs shows RT rmap logic is used in both persistent and transient repair/scrub-style workflows.
