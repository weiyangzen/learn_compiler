# Research: sources/bpf-next/fs/ntfs/inode.c

Source group: `group-003631-5264ad7f2529`
Grouped report: `Docs/researches/groups/group-003631-5264ad7f2529_research.md`

## `sources/bpf-next/fs/ntfs/inode.c`
- Purpose: NTFS inode lifecycle and persistence: inode cache matching/init, normal/attribute/index iget, on-disk MFT parsing, mount-time `$MFT` bootstrap, extent attachment, attribute-list management, low-level attr pread/pwrite, writeback, eviction, and mount option reporting.
- Important symbols: `ntfs_test_inode()`, `ntfs_init_locked_inode()`, `ntfs_iget()/ntfs_attr_iget()/ntfs_index_iget()`, `ntfs_read_locked_inode()`, `ntfs_read_locked_attr_inode()`, `ntfs_read_locked_index_inode()`, `ntfs_read_inode_mount()`, `__ntfs_write_inode()`, `ntfs_inode_sync_filename()`, `ntfs_inode_add_attrlist()`, `ntfs_inode_free_space()`, `ntfs_inode_attr_pread()/pwrite()`, `ntfs_set_vfs_operations()`, and inode destruction helpers.
- Dependencies: almost every NTFS subsystem shown here: attributes, runlists, index handling, EA/ACL/reparse/object-id helpers, iomap, MFT I/O/fixups, attrlist utilities, and VFS inode/page-cache primitives.
- Integration role: this is the central bridge between NTFS on-disk records and Linux inodes. Other modules rely on it to open fake attribute/index inodes, resolve extent records, flush metadata, and expose correct VFS ops based on file type and NTFS flags.
- Risks: mount-time `$MFT` bootstrap is highly delicate and manually stages enough metadata to allow normal inode reading later; corruption handling is intentionally aggressive and often marks the volume erroneous. `ntfs_read_locked_inode()` ignores the return value of `ntfs_ea_get_wsl_inode()`, so malformed/missing WSL EAs can be silently tolerated after `NInoSetHasEA()`. `ntfs_inode_close()` visibly dereferences `ni->ext.base_ntfs_ino` before checking it, which looks unsafe unless callers guarantee extent-only use.
- Study notes: read paths split into three categories: normal inode, fake attribute inode, fake index inode. Writeback also splits: base inodes perform full standard-info and filename-index sync; attribute/extents mostly piggyback on their base inode. The attr-list code is important because many later lookup/move operations assume attributes may live outside the base MFT record.
