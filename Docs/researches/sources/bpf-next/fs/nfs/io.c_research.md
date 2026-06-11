# Research: sources/bpf-next/fs/nfs/io.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/io.c`
Implements the buffered-vs-direct-I/O exclusion protocol using `inode->i_rwsem` plus `NFS_INO_ODIRECT`. Main symbols are `nfs_start_io_read/write/direct()` and matching `nfs_end_*()`, with `nfs_block_buffered()` as the direct-I/O slow-path helper. Dependencies are minimal: `struct inode`, `struct nfs_inode`, `nfs_sync_mapping()`, and inline helpers from `internal.h`. Integration role: higher-level read/write/direct paths call these to serialize buffered I/O against O_DIRECT semantics without globally blocking same-mode concurrency. Risks/study notes: the fast path is optimistic shared-lock acquisition; slow paths upgrade to exclusive lock and toggle the ODIRECT bit. Correct lock pairing matters, and buffered reads are intentionally serialized against buffered writes/truncates because writes take exclusive `i_rwsem`.
