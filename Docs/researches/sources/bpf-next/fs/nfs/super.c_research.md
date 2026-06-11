# Research: sources/bpf-next/fs/nfs/super.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/super.c`
- Purpose: NFS client superblock lifecycle, mount/remount negotiation, mount-option reporting, and global filesystem registration.
- Important symbols/configuration: `nfs_sops` defines superblock ops; `register_nfs_fs`/`unregister_nfs_fs` register v2/v3/v4 filesystems plus sysctl/shrinker hooks; `nfs_try_mount_request`, `nfs_request_mount`, and `nfs_try_get_tree` drive mountd-assisted setup; `nfs_fill_super`, `nfs_get_tree_common`, and `nfs_reconfigure` finalize or revalidate a superblock; many `module_param*` exports expose NFSv4 tunables.
- Dependencies/integration: Talks to RPC clients, mount protocol helpers, security mount options, fscache, sysfs, and per-server/client structures. It is the bridge between `fs_context`/VFS mount APIs and protocol-specific `rpc_ops->create_server`.
- Risks/study notes: Mount sharing rules are strict and spread across address, fsid, user namespace, security options, auth flavor, and many mount flags. `nfs_try_mount_request` also performs auth-flavor fallback logic that can materially change transport/auth behavior even without an explicit `sec=` option.
