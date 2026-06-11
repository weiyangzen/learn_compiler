# Research: sources/bpf-next/fs/nfs/sysfs.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/sysfs.c`
- Purpose: Builds the NFS sysfs tree for global, per-netns, and per-server objects, and exposes server control/identity attributes like shutdown and implementation ID.
- Important symbols/configuration: `nfs_sysfs_init/exit` create the top-level `fs/nfs` kset; `nfs_netns_sysfs_setup/destroy` manage netns-visible `identifier`; `shutdown_store` marks `NFS_MOUNT_SHUTDOWN` and cancels RPC clients; `nfs_sysfs_add_server`, `nfs_sysfs_move_server_to_sb`, and `nfs_sysfs_link_rpc_client` manage per-server entries and symlinks.
- Dependencies/integration: Uses kobject/kset infrastructure, net namespace tagging, NLM shutdown, RPC task cancellation, and server/client state from NFS core. `super.c` renames server sysfs entries when a superblock becomes active.
- Risks/study notes: Lifetime handling is nontrivial: two kobjects exist per netns client object, and server shutdown is coordinated across all superblocks of an `nfs_client`. The identifier attribute uses RCU plus `xchg`, so readers/writers depend on correct grace-period cleanup.
