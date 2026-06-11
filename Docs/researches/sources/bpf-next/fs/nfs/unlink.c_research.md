# Research: sources/bpf-next/fs/nfs/unlink.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs/unlink.c`
- Purpose: Implements client-side “sillyrename” and asynchronous unlink/rename machinery used when unlinking open files on state-light NFS protocols.
- Important symbols/configuration: `nfs_async_unlink`, `nfs_complete_unlink`, `nfs_async_rename`, and `nfs_sillyrename` are the key flows; `nfs_unlink_ops` and `nfs_rename_ops` provide RPC completion/release callbacks; `DCACHE_NFSFS_RENAMED` marks dentries with queued sillydelete state.
- Dependencies/integration: Uses generic RPC task infrastructure, NFS protocol callbacks (`unlink_setup`, `rename_setup`, `*_done`, `*_rpc_prepare`), dcache parallel lookup, superblock active refs, and delegation return hooks.
- Risks/study notes: Correctness depends on dentry state transitions and deferred cleanup. The code transfers opaque `d_fsdata` ownership between dentries, waits on parallel lookup races, and must tolerate unknown rename outcomes by forcing lookup revalidation.
