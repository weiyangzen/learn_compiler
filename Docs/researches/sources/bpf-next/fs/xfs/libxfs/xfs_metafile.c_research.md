# Research: sources/bpf-next/fs/xfs/libxfs/xfs_metafile.c

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_metafile.c`
Purpose: metadata-inode flagging and block-reservation accounting for metadata files such as realtime metadata btrees.

Important symbols/configuration:
- `xfs_metafile_type_str`: enum-to-string lookup.
- `xfs_metafile_set_iflag`, `xfs_metafile_clear_iflag`: force metadata inode mode/uid/gid/flag policy and update inode stats.
- Reservation helpers: `xfs_metafile_resv_can_cover`, `xfs_metafile_resv_critical`, `xfs_metafile_resv_alloc_space`, `xfs_metafile_resv_free_space`, `xfs_metafile_resv_free`, `xfs_metafile_resv_init`.
- Reservation state tracked on `xfs_mount` via `m_metafile_resv_target/avail/used` under `m_metafile_resv_lock`.

Dependencies:
- Uses superblock free-space accounting, delalloc accounting, realtime group iterators, rtrmap/rtrefcount reserve calculators, and transaction sb updates.

Integration role:
- Enforces that metadata inodes are structurally hidden and specially flagged.
- Provides reserved-space pool so critical metadata btrees can allocate even when free space is low.

Risks:
- Reservation accounting mixes hidden free blocks, delalloc counters, and ondisk sb deltas; mistakes would distort space accounting.
- Overrun logic explicitly allows allocations beyond reservation by consuming free space; callers must mark allocations with `XFS_AG_RESV_METAFILE`.

Study notes:
- Current reservation policy is focused on realtime metadata files; new metadata btrees must be added explicitly.
- `xfs_metafile_resv_critical` is both a policy threshold and an errortag injection point.
