# Research: sources/bpf-next/fs/gfs2/super.h

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/super.h`
- Purpose: superblock-facing declarations plus the supported on-disk format window.
- Important symbols/config: `GFS2_FS_FORMAT_MIN/MAX`, `gfs2_jindex_size()` inline helper, and prototypes for mount-time/statfs/freeze/sysfs helpers used across GFS2.
- Dependencies/integration/risk/study notes: this is the small coordination header tying superblock code to journaling, statfs, sysfs, and xattr handler tables; format constants are relevant to on-disk compatibility-sensitive code such as xattr type validation.
