# Research: sources/bpf-next/fs/gfs2/sys.h

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/sys.h`
- Purpose: narrow public header for sysfs setup/teardown and explicit journal recovery triggering.
- Important symbols/config: `gfs2_sys_fs_add()`, `gfs2_sys_fs_del()`, `gfs2_sys_init()`, `gfs2_sys_uninit()`, `gfs2_recover_set()`.
- Dependencies/integration/risk/study notes: small but important integration seam between mount/unmount code and sysfs/recovery plumbing.
