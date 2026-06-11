# Research: sources/bpf-next/fs/hfsplus/inode.c

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/inode.c`
- Implements inode-facing data and metadata operations: address-space ops, open/release, setattr/getattr, fsync, inode creation/deletion, fork import/export, and catalog entry read/write.
- Important symbols: `hfsplus_aops`, `hfsplus_btree_aops`, `hfsplus_dentry_operations`, `hfsplus_new_inode()`, `hfsplus_cat_read_inode()`, `hfsplus_cat_write_inode()`, `hfsplus_file_fsync()`, `hfsplus_fileattr_get/set()`.
- Dependencies/integration: relies on extent mapping (`hfsplus_get_block`, `hfsplus_ext_write_extent`, `hfsplus_file_truncate`), catalog B-tree helpers, xattr listing, ioctl dispatch, and superblock commit helpers; this is the bridge from VFS inode/file methods to HFS+ catalog/extents/volume-header persistence.
- Risks/study notes: `hfsplus_file_fsync()` manually coordinates dirty bits across catalog/extents/attr/allocation files and superblock, so missed flag transitions can lose metadata; `hfsplus_release_folio()` frees cached bnodes based on folio index math and refcounts; resource-fork handling redirects open/release through `rsrc_inode`; permission decoding trusts on-disk `mode` enough to reject invalid file types with `-EIO`.
