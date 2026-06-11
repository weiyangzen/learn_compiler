# Research: sources/bpf-next/fs/xfs/xfs_export.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_export.c`
- Provides XFS `export_operations` for NFS/exportfs: filehandle encoding, filehandle decode to dentry/parent, parent lookup, and metadata commit forcing.
- Key logic is `xfs_fs_encode_fh` choosing 32-bit vs 64-bit fileid layouts depending on inode-number mode, and `xfs_nfs_get_inode` turning exported inode/generation pairs into live inodes while translating stale/corrupt lookup failures to `-ESTALE`. Dependencies include `xfs_iget`, unlinked-inode reload, dentry alias creation, and optional block export ops.
- Risks are all in handle stability and stale-handle behavior: generation mismatches, private inodes, and corrupted inode clusters must degrade cleanly. Study note: `xfs_fileid_length` and `XFS_FILEID_TYPE_64FLAG` drive the on-wire ABI.
