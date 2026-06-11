# Research: sources/bpf-next/fs/jfs/jfs_mount.c

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_mount.c`
- Purpose: mount-time initialization for JFS aggregates/filesets: validates the superblock, opens special inodes/maps, enables logging, and records mount state.
- Important symbols/configuration: `chkSuper()` enforces JFS signature/version, 4K block size (`PSIZE` only), secondary AIM/AIT sanity, and group-commit flag; `jfs_mount_rw()` reopens maps on remount-rw and calls `lmLogOpen()`, `updateSuper(FM_MOUNT)`, `logMOUNT()`.
- Dependencies/integration: uses `readSuper/updateSuper`, `diReadSpecial/diMount/diUnmount`, `dbMount/dbUnmount`, and `lmLogOpen`; populates `jfs_sb_info` fields like `ipaimap`, `ipbmap`, `ipimap`, `logpxd`, `logdev`, `loguuid`.
- Risks/study notes: mount error unwinding is manual and order-sensitive; `chkSuper()` mutates in-memory superblock flags (`JFS_BAD_SAIT`, `JFS_GROUPCOMMIT`) after validating descriptors; `logMOUNT()` writes an aggregate-level journal record so replay can stop at the right point.
