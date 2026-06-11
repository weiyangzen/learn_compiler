# Research: sources/bpf-next/fs/jfs/jfs_acl.h

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/jfs_acl.h`
- Purpose: small ACL interface header. It exposes `jfs_get_acl`, `jfs_set_acl`, and `jfs_init_acl` when `CONFIG_JFS_POSIX_ACL` is enabled, otherwise only a stub `jfs_init_acl()` returning 0.
- Dependencies/integration/risk: integrates CONFIG gating into callers without forcing `#ifdef`s everywhere. Study note: only `jfs_init_acl` is stubbed here; callers for get/set must be conditionally wired elsewhere, which matches the ops table in `file.c`.
