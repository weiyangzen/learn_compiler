# Research: sources/bpf-next/fs/f2fs/inode.c

Source group: `group-003579-0c47a0521be8`
Grouped report: `Docs/researches/groups/group-003579-0c47a0521be8_research.md`

## `sources/bpf-next/fs/f2fs/inode.c`
- Purpose: inode lifecycle management: loading from disk, sanity checking, checksum verification, inode-page updates, dirtying rules, writeback, and final eviction/deletion handling.
- Important symbols: `do_read_inode()` populates VFS inode fields from the on-disk `f2fs_inode`; `sanity_check_inode()` and `sanity_check_compress_inode()` validate feature/layout consistency; `f2fs_iget()` instantiates normal and meta inodes and binds their ops tables; `f2fs_update_inode()` serializes in-memory state back to the inode node page; `f2fs_write_inode()` and `f2fs_evict_inode()` handle persistence and teardown.
- Configuration and feature gates: compression support affects inode validation and serialization; inode checksums depend on feature bits and `CONFIG_F2FS_CHECK_FS`; extra attributes gate project quota, crtime, flexible inline xattrs, and compression metadata; meta inode handling includes `F2FS_NODE_INO`, `F2FS_META_INO`, and `F2FS_COMPRESS_INO`.
- Dependencies: tightly coupled to node-page access, extent trees, inline-data helpers, xattrs, segment/checkpoint state, quota, fscrypt, and inode flag machinery. It also chooses address_space ops and file/inode ops for the rest of the filesystem.
- Integration role: this is the boundary between on-disk inode encoding and live VFS objects. Nearly every other F2FS subsystem depends on the invariants established here.
- Risks: many corruption paths are detected here first, with escalation to `SBI_NEED_FSCK` or checkpoint stop. Eviction is especially delicate because it must coordinate orphan handling, truncation, quota repair, extent teardown, atomic-write cleanup, and dirty-state cleanup without leaving dangling metadata.
- Study notes: read `do_read_inode()` and `f2fs_update_inode()` together; they define the wire format mapping. Then read `f2fs_iget()` and `f2fs_evict_inode()` to understand lifecycle endpoints and how special/meta inodes diverge from regular files.
