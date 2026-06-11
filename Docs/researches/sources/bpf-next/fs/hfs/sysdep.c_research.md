# Research: sources/bpf-next/fs/hfs/sysdep.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/sysdep.c`
- Purpose: HFS dentry operations and timezone-sensitive revalidation.
- Important symbols: `hfs_revalidate_dentry()` updates inode timestamps if `sys_tz` changed since the inode was cached; `hfs_dentry_operations` binds `d_revalidate`, `d_hash`, and `d_compare`.
- Dependencies/integration: depends on `HFS_I(inode)->tz_secondswest` and string helpers from `string.c`. Installed as the default dentry ops at mount time.
- Risks/study notes: revalidation is not purely lookup-related; it mutates in-memory timestamps on timezone changes. That makes dentry hits observable state-update points.
