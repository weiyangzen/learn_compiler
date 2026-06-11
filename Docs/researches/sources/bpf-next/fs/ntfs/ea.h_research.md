# Research: sources/bpf-next/fs/ntfs/ea.h

Source group: `group-003631-5264ad7f2529`
Grouped report: `Docs/researches/groups/group-003631-5264ad7f2529_research.md`

## `sources/bpf-next/fs/ntfs/ea.h`
- Purpose: public declarations for NTFS EA/xattr/ACL support.
- Important symbols: flag bits `NTFS_EA_UID`, `NTFS_EA_GID`, `NTFS_EA_MODE`; exported xattr handler table `ntfs_xattr_handlers`; WSL EA helpers; `ntfs_listxattr`; ACL prototypes or `NULL` fallbacks when POSIX ACL is disabled.
- Dependencies: VFS xattr and ACL types from included kernel headers elsewhere in the build.
- Integration role: consumed by inode/file code to surface listxattr/get_acl/set_acl hooks and to propagate UID/GID/mode changes into NTFS EAs.
- Risks: the header declares `ntfs_ea_set_wsl_not_symlink()` but no implementation is visible in the provided subset, so its definition must come from elsewhere or this would be a linkage issue.
- Study notes: this header is intentionally thin; most real policy lives in `ea.c`.
