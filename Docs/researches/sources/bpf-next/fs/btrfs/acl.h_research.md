# Research: sources/bpf-next/fs/btrfs/acl.h

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/btrfs/acl.h`
- Purpose: public ACL interface for Btrfs with build-time stubs when POSIX ACL support is disabled.
- Key configuration: under `CONFIG_BTRFS_FS_POSIX_ACL` it declares `btrfs_get_acl`, `btrfs_set_acl`, and `__btrfs_set_acl`; otherwise it exports NULL function pointers for VFS hooks and an inline `__btrfs_set_acl()` returning `-EOPNOTSUPP`.
- Integration/study notes: this header is the feature gate consumed by inode/dentry operation tables. The NULL macro pattern is deliberate for VFS hook registration, while the inline fallback preserves internal callsites.
