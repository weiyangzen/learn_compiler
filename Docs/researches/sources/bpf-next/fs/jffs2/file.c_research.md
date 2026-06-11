# Research: sources/bpf-next/fs/jffs2/file.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/file.c`
- Purpose: regular-file VFS operations, address-space operations, page/folio read path, and writeback into JFFS2 inode nodes.
- Important symbols/config: exported `jffs2_file_operations`, `jffs2_file_inode_operations`, `jffs2_file_address_operations`; key helpers `jffs2_fsync()`, `jffs2_do_readpage_nolock()`, `jffs2_write_begin()`, `jffs2_write_end()`.
- Dependencies: folio/pagecache APIs, `jffs2_read_inode_range()`, `jffs2_write_inode_range()`, reservation helpers, and per-inode/per-superblock locks.
- Integration role: turns page-cache reads/writes into append-only flash nodes and hole nodes as needed.
- Risks: write path depends on strict lock ordering between folio locks, `f->sem`, and `c->alloc_sem`; `write_begin` may emit a zero-compression hole node when writing past EOF; `write_end` writes padded/aligned ranges and may clear uptodate on partial persistence.
- Study notes: JFFS2 writes whole pages opportunistically when ending exactly at page boundary to reduce node count; `fsync` explicitly triggers GC-assisted write-buffer flush for the inode.
