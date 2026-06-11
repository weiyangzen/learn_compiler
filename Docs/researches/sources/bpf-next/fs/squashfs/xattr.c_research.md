# Research: sources/bpf-next/fs/squashfs/xattr.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/xattr.c`
- Purpose: xattr enumeration and retrieval.
- Important symbols: `squashfs_listxattr()`, `squashfs_xattr_get()`, per-namespace `xattr_handler`s for user/trusted/security, `squashfs_xattr_handler()`.
- Dependencies: xattr metadata layout, metadata cache, inode-private xattr locator fields, capability checks for trusted xattrs.
- Integration role: attached through `sb->s_xattr` and inode ops where applicable.
- Risks: xattr parsing must correctly skip either inline or out-of-line values (`SQUASHFS_XATTR_VALUE_OOL`); malformed sizes can cascade into bad reads. Trusted namespace visibility is privilege-gated.
- Study notes: handlers expose namespace prefixing, but actual name/value bytes still live in SquashFS-specific metadata format.
