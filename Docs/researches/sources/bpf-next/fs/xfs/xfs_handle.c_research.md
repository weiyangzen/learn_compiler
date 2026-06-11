# Research: sources/bpf-next/fs/xfs/xfs_handle.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_handle.c`
- Implements privileged handle-based operations: path/fd to handle conversion, open/readlink by handle, handle-based attr list/multi-op, and parent-pointer retrieval for inodes or handles.
- Important symbols are `xfs_filehandle_init`, `xfs_khandle_to_dentry` / `_inode`, `xfs_ioc_attr_list`, `xfs_attrmulti_by_handle`, and `xfs_ioc_getparents(_by_handle)`. Dependencies include exportfs/NFS inode decoding, VFS open/readlink, XFS xattr/parent-pointer machinery, and capability checks (`CAP_SYS_ADMIN` everywhere important).
- Risks are ABI and privilege sensitive: handle validation must reject bad sizes/types, direct inode lookup avoids full dentry-tree reconstruction for `GETPARENTS`, and attr-list cursor/buffer packing must be exact. Study note: this file mixes older handle ioctls with newer parent-pointer enumeration; they share the same privileged handle plumbing.
