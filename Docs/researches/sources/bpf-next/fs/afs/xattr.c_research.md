# Research: sources/bpf-next/fs/afs/xattr.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/afs/xattr.c`
Purpose: expose AFS/YFS metadata and ACL operations through xattrs instead of pioctl. Key pieces are the xattr handlers (`afs.acl`, `afs.yfs.*`, `afs.cell`, `afs.fid`, `afs.volume`), helper `afs_make_acl()`, and small operation tables mapping to AFS or YFS ACL RPCs. Integration is straightforward with vnode operations and `yfs_free_opaque_acl()` from the YFS client; risks are ABI/UX details like `-ERANGE`, `-ENODATA` vs `-ENOTSUPP`, and stringly-selected YFS subattributes.
