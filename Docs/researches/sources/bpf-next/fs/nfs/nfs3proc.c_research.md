# Research: sources/bpf-next/fs/nfs/nfs3proc.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs3proc.c`
Contains NFSv3 client-side procedure stubs and the exported `nfs_v3_clientops` dispatch table. Major areas: synchronous RPC wrapper with `-EJUKEBOX` retry logic, root/fsinfo/getattr/setattr/lookup/access/readlink/create/remove/link/symlink/mkdir/rmdir/mknod/readdir/statfs/pathconf handlers, async read/write/commit completion hooks, lock handling via lockd/NLM, LOCALIO probing hooks, and inode operation tables for NFSv3 files/dirs. Dependencies are extensive: `nfs3_procedures`, `iostat.h`, ACL helpers, lockd, page I/O, common inode/dentry helpers, and optional LOCALIO. Integration role: this is the functional NFSv3 behavior layer bound into `struct nfs_rpc_ops`, translating VFS intents into specific RPC calls and post-op inode updates. Risks/study notes: many ops allocate temporary `nfs_fattr` buffers and must refresh or invalidate caches correctly; create paths degrade from EXCLUSIVE to GUARDED to UNCHECKED on `-ENOTSUPP`; async read/write/commit done handlers can restart after jukebox delays; LOCALIO probing is throttled via a power-of-two module parameter and only attempts re-enable after successful normal I/O.
