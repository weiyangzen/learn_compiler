# Research: sources/bpf-next/fs/xfs/xfs_discard.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_discard.c`
- Purpose: implements batched, low-latency `FITRIM`/discard for data and realtime space using busy-extent exclusion and asynchronous discard issuance.
- Important symbols: `xfs_discard_extents`, `xfs_trim_gather_extents`, `xfs_trim_perag_extents`, `xfs_trim_datadev_extents`, `xfs_trim_rtdev_extents`, `xfs_ioc_trim`, plus RT-specific helpers under `CONFIG_XFS_RT`.
- Dependencies/configuration: relies on AG free-space btrees (`bnobt`/`cntbt`), busy extent tracking, discard bios, workqueue completion (`xfs_discard_wq`), and optional realtime group/bitmap walking.
- Integration role: marks free extents busy-under-discard while holding AG/RT metadata locks, then issues discard after dropping those locks so allocation can proceed without long lock stalls. `xfs_ioc_trim` maps userspace byte ranges onto data+rt device address spaces.
- Risks: concurrency model is subtle: correctness depends on busy extents preventing reallocation until discard completion. Error handling is “best effort” with `last_error`; interruption via signals/freezer can terminate partial progress. RT behavior diverges significantly between rtgroups and legacy rtbitmap mode.
