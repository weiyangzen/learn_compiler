# Research: sources/bpf-next/fs/nfs/nfs4super.c

Source group: `group-003613-025797349a18`
Grouped report: `Docs/researches/groups/group-003613-025797349a18_research.md`

## `sources/bpf-next/fs/nfs/nfs4super.c`
Purpose: NFSv4 superblock/mount integration, including mount traversal through server root, referral traversal protection, inode eviction behavior, and module init/exit registration.

Important symbols/configuration:
- `nfs4_sops` defines NFSv4 `super_operations`.
- `struct nfs_subversion nfs_v4` registers this subversion with VFS/RPC/xattr hooks.
- `nfs4_write_inode()` extends generic NFS writeback with `pnfs_layoutcommit_inode()`.
- `nfs4_evict_inode()` tears down pages, delegations, pNFS layouts, generic inode state, and v4 xattr cache state.
- Referral loop guard: `struct nfs_referral_count`, `nfs_referral_loop_protect()`, `nfs_referral_loop_unprotect()`, `NFS_MAX_NESTED_REFERRALS = 2`.
- Mount flow: `do_nfs4_mount()`, `nfs4_try_get_tree()`, `nfs4_get_referral_tree()`.
- Module hooks: `init_nfs_v4()`, `exit_nfs_v4()`.

Dependencies/integration:
- Works with `fs_context`, `fc_mount()`, `mount_subtree()`, NFS server constructors (`nfs4_create_server()`, `nfs4_create_referral_server()`), idmapper, DNS resolver, sysctl registration, pNFS SSC/xattr features, and version registration.
- Hostname-to-source formatting explicitly brackets IPv6 hostnames.

Risks:
- Referral loop protection is task-based global state; correctness assumes protect/unprotect pairing on the same task.
- `NFS_MAX_NESTED_REFERRALS` is intentionally low and may reject deeper valid referral chains.
- Mount path duplicates the fs context and mutates `source`; failures must free the temporary context cleanly.

Study notes:
- NFSv4 mount semantics differ from older versions: mount server root first, then walk to export path.
- Inode eviction here is also a state cleanup boundary for delegation/pNFS artifacts, not just page cache teardown.
