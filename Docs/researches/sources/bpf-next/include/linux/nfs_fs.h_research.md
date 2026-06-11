# Research: sources/bpf-next/include/linux/nfs_fs.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs_fs.h`
- Purpose: main in-kernel NFS client inode/open-context API and state definitions.
- Key symbols: `nfs_access_entry`, `nfs_lock_context`, `nfs_file_localio`, `nfs_open_context`, `nfs_open_dir_context`, `nfs_inode`, cache-validity and flag bits, `NFS_I/NFS_SERVER/NFS_PROTO` helpers, extensive client operation declarations.
- Dependencies/integration: central client header tying VFS inode state, RPC ops, delegations, pNFS, writeback, netfs integration, localio, and directory/open context management together.
- Risks/study notes: `struct nfs_inode` overlays `struct inode` and optionally `struct netfs_inode`; many cache invalidation bits are separate from state flags; inline revalidation helpers mutate shared state under inode lock.
