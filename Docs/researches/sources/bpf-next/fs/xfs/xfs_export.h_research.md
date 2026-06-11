# Research: sources/bpf-next/fs/xfs/xfs_export.h

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_export.h`
- Defines XFS-specific NFS filehandle format notes, packed `struct xfs_fid64`, and the exported inode lookup helper `xfs_nfs_get_inode`.
- The header documents all wire formats, including parent-containing variants and the 64-bit inode-number flag `XFS_FILEID_TYPE_64FLAG`.
- Integration role is ABI-facing documentation plus the small type definition used by export/handle code. Risk/study note: the packed layout matters because these fields go on the wire.
