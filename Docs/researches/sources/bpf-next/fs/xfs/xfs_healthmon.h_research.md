# Research: sources/bpf-next/fs/xfs/xfs_healthmon.h

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_healthmon.h`
- Purpose: declares the in-kernel health monitor object, internal queued event format, event/domain enums, and the reporting/ioctl APIs.
- Important symbols/config: `struct xfs_healthmon` stores weak mount identity (`mount_cookie`), queue state (`first_event`/`last_event`), output-buffer cursors, wait queue, verbosity bit, and total/lost counters. `struct xfs_healthmon_event` is a tagged union for lost/fs/group/inode/shutdown/media/file-range payloads.
- Dependencies/integration/risks: this header is the contract between producers in XFS and the monitor implementation in `xfs_healthmon.c`. The buffer fields are explicitly protected by `inode_lock`, while queue/counter fields use `hm->lock`; understanding that split is key when reading the implementation.
