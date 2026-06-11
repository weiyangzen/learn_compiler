# Research: sources/bpf-next/fs/affs/inode.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/inode.c`
Purpose: inode load/store, setattr, eviction, creation, and directory-entry creation. Key symbols: `affs_iget()`, `affs_write_inode()`, `affs_setattr()`, `affs_evict_inode()`, `affs_new_inode()`, `affs_add_entry()`.
Dependencies: AFFS block parsing, protection/mode conversion, file/dir/symlink ops tables, metadata buffer management, and allocator/hash helpers. Integration role: translates AFFS header blocks to VFS inodes and persists inode metadata back.
Risks: inode number equals disk block number, so block corruption directly affects inode identity; `affs_setattr()` truncates immediately and depends on `affs_truncate()` for data cleanup. Study notes: `affs_iget()` selects file type by `tail->stype`, sets OFS/FFS aops accordingly, and initializes extension-cache state; `affs_add_entry()` handles both normal entries and separate link-header blocks.
