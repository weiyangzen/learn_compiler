# Research: sources/bpf-next/fs/fuse/xattr.c

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/fuse/xattr.c`
- Purpose: implements FUSE xattr set/get/list/remove operations and installs the generic xattr handler table.
- Important symbols/config: `fuse_setxattr`, `fuse_getxattr`, `fuse_listxattr`, `fuse_removexattr`, `fuse_xattr_handler`, `fuse_xattr_handlers`; per-connection negative capability caches are `no_{set,get,list,remove}xattr`, and `setxattr_ext` chooses extended input struct size.
- Dependencies/integration: uses `fuse_simple_request`, VFS xattr handler callbacks, `fuse_update_ctime`, and xattr size caps (`XATTR_SIZE_MAX`, `XATTR_LIST_MAX`).
- Risks: list parsing defensively validates NUL-terminated name packing via `fuse_verify_xattr_list`; `-ENOSYS` permanently flips the per-connection “unsupported” bits, so server capability behavior matters.
- Study notes: size-zero `getxattr`/`listxattr` are treated as “query required buffer size” operations by switching the output payload type.
