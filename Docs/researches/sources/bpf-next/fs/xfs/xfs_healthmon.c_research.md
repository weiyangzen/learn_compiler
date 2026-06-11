# Research: sources/bpf-next/fs/xfs/xfs_healthmon.c

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_healthmon.c`
- Purpose: implements XFS live health monitoring as an anon-inode FD that streams filesystem health events to userspace. Core entry points are `xfs_ioc_health_monitor`, `xfs_healthmon_read_iter`, `xfs_healthmon_poll`, `xfs_healthmon_release`, and the `xfs_healthmon_report_*` producers.
- Important symbols/config: `DETACHED_MOUNT_COOKIE`, `XFS_HEALTHMON_MAX_EVENTS`, `XFS_HEALTHMON_MAX_OUTBUF`; lifetime is managed with `refcount_t`, RCU (`mp->m_healthmon`), `xfs_healthmon_lock`, and `hm->lock`. Event coalescing happens in `xfs_healthmon_merge_events`; UAPI translation happens in `xfs_healthmon_format_v0` via `domain_map`, `type_map`, and `shutdown_map`.
- Dependencies/integration/risks: depends on mount health hooks (`xfs_health*`), `fserror_event`, anon inode/file ops, wait queues, and ioctl plumbing. It is the bridge from internal corruption/media/shutdown/file-I/O signals to a userspace daemon. Study the detach/unmount path carefully: it uses a weak mount cookie, preallocated unmount event, and wakeups to avoid pinning the mount; also note the subtle coupling between internal event size checks in `xfs_healthmon_format_pop` and the exported V0 record size.
