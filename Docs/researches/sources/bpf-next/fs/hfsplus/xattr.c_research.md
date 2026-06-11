# Research: sources/bpf-next/fs/hfsplus/xattr.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hfsplus/xattr.c`
- Purpose: core HFS+ extended-attribute implementation, including attribute-tree creation, set/get/list/remove operations, namespace handling, and special Finder Info / ACL flag treatment.
- Important symbols: `hfsplus_xattr_handlers[]` registers namespace handlers; `hfsplus_create_attributes_file()` lazily builds the on-disk attributes B-tree; `__hfsplus_setxattr()`, `__hfsplus_getxattr()`, `hfsplus_listxattr()`, and `hfsplus_removexattr()` implement the VFS-facing behavior; helper logic includes `is_known_namespace()`, `name_len()`, and `copy_name()`.
- Dependencies: HFS+ catalog and attr B-tree helpers (`hfs_find_init`, `hfsplus_find_cat`, `hfsplus_find_attr`, `hfsplus_create_attr`, `hfsplus_replace_attr`, `hfsplus_delete_attr`), inode dirtying helpers, Unicode conversion, Linux xattr namespace constants, and page cache primitives for writing attributes-file nodes.
- Integration role: bridges VFS xattr APIs to HFS+ storage rules. Finder Info is stored in catalog records, while normal xattrs go into the attributes file/B-tree; catalog flags `HFSPLUS_XATTR_EXISTS` and `HFSPLUS_ACL_EXISTS` keep higher-level metadata in sync.
- Risks/study notes: creation of the attributes file is serialized by `attr_tree_state`, but concurrent callers can still see `-EAGAIN`; only inline-data xattrs are supported on read, so fork/extents-based xattrs fail with `-EOPNOTSUPP`. Name assembly uses fixed-size buffers sized from `NLS_MAX_CHARSET_SIZE * HFSPLUS_ATTR_MAX_STRLEN`, so truncation assumptions should be checked alongside string conversion routines.
