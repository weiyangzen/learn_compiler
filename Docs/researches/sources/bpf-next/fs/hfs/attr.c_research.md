# Research: sources/bpf-next/fs/hfs/attr.c

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/hfs/attr.c`
- Purpose: exposes classic Macintosh file type and creator codes as HFS xattrs.
- Important symbols/config: `enum hfs_xattr_type`, internal record mutators `__hfs_setxattr()` / `__hfs_getxattr()`, VFS handlers `hfs_xattr_get()` / `hfs_xattr_set()`, and handler table entries `hfs.creator` / `hfs.type`.
- Dependencies/integration/risk/study notes: walks the catalog B-tree via `hfs_find_init()`, `hfs_brec_find()`, and `hfs_bnode_read/write()` to edit `struct hfs_cat_file`; only regular, non-resource-fork files are supported and values must be exactly 4 bytes, so behavior is intentionally narrow.
