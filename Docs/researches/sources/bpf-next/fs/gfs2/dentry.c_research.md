# Research: sources/bpf-next/fs/gfs2/dentry.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/dentry.c`
- Purpose: supplies GFS2 dentry operations for revalidation, hashing, and deletion policy.
- Important symbols/config: `gfs2_drevalidate`, `gfs2_dhash`, `gfs2_dentry_delete`, `gfs2_dops`.
- Dependencies/integration: revalidation uses directory glocks plus `gfs2_dir_check`; hashing uses `gfs2_disk_hash`; deletion policy consults the inode’s iopen glock and `GLF_DEMOTE`.
- Risks: `d_revalidate` returns `-ECHILD` for RCU lookup and conditionally grabs a shared glock, so path lookup behavior depends on lock state and the lock module presence. Bad inodes invalidate dentries immediately.
- Study notes: this file is mostly VFS glue; it reflects GFS2’s distributed cache-coherency needs during lookup.
