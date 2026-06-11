# Research: sources/bpf-next/fs/affs/dir.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/dir.c`
Purpose: directory file operations and `readdir` implementation. Key symbols: `struct affs_dir_data`, `affs_dir_operations`, `affs_dir_inode_operations`, `affs_readdir()`.
Dependencies: directory hash-table layout from AFFS blocks, inode versioning (`inode_query_iversion`), generic dir helpers, and AFFS directory lock wrappers. Integration role: directory VFS surface for existing and newly created directories.
Risks: `ctx->pos` encodes `hash_pos` and `chain_pos` into 16-bit halves, so long hash chains trigger warning/reset behavior; block read errors during iteration surface as `-EIO`. Study notes: cached resume uses inode iversion plus last `ino` to skip rescanning unchanged directories.
