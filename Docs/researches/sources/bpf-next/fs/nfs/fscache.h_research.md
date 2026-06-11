# Research: sources/bpf-next/fs/nfs/fscache.h

Source group: `group-003610-e19837409175`
Grouped report: `Docs/researches/groups/group-003610-e19837409175_research.md`

## `sources/bpf-next/fs/nfs/fscache.h`
- Purpose: FS-Cache/netfs-facing declarations and inline helpers, with full implementations under `CONFIG_NFS_FSCACHE` and stubs otherwise.
- Important symbols:
  `struct nfs_fscache_inode_auxdata` defines on-disk coherency metadata: mtime, ctime, and NFSv4 change attribute.
  `struct nfs_netfs_io_data` is the bridge object used when one netfs subrequest fans out into multiple NFS RPC completions.
  `nfs_netfs_put` is the key completion combiner; only the last RPC completion calls `netfs_read_subreq_terminated`.
  helpers for auxdata update, cache invalidation, folio release, and pageio/netfs pointer plumbing.
- Dependencies/configuration: nearly every useful symbol is gated by `CONFIG_NFS_FSCACHE`; the `#else` side preserves callers with no-op or `-ENOBUFS` behavior.
- Integration role: abstracts the optional cache layer away from the rest of the NFS client and provides the small inline contracts used in inode/pageio code.
- Risks:
  `nfs_netfs_put` explicitly clamps transferred length to the subrequest length to suppress overread warnings; that signals a known semantic mismatch between NFS pageio and netfs accounting.
  `folio_test_private_2` handling is marked deprecated but still part of release logic.
- Study notes: use this header to understand which cache hooks are mandatory call sites in core inode/read code and which disappear entirely when FS-Cache is disabled.
