# Research: sources/bpf-next/fs/jfs/ioctl.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/ioctl.c`
- Purpose: JFS ioctl and file-attribute translation layer. Important pieces are the `jfs_map[]` flag table, `jfs_fileattr_get()`, `jfs_fileattr_set()`, and `jfs_ioctl()` with `FITRIM` handling.
- Dependencies/integration/risk: bridges JFS on-disk `mode2` flags to generic FS_* flags, updates inode flags/ctime/dirty state, and routes trim requests to `jfs_ioc_trim()`. Risks are mostly permission/policy related: special files reject fileattr ops, quota files are protected, and `FITRIM` is CAP_SYS_ADMIN-only and device-capability checked.
