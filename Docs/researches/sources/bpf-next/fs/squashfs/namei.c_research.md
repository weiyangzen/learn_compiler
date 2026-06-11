# Research: sources/bpf-next/fs/squashfs/namei.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/namei.c`
- Purpose: pathname lookup within a directory.
- Important symbols: `get_dir_index_using_name()` scans optional directory indexes by filename; `squashfs_lookup()` walks headers and entries until match or alphabetical cutoff, then constructs inode locator with `SQUASHFS_MKINODE()`.
- Dependencies: directory metadata layout, `squashfs_read_metadata()`, `squashfs_iget()`, dcache alias splicing.
- Integration role: `squashfs_dir_inode_ops.lookup`.
- Risks: lookup short-circuits based on first-character ordering and exact string match assumptions; corrupted directory metadata yields `-EIO`.
- Study notes: directories are sorted alphabetically on disk, and the index is a coarse per-metablock accelerator rather than a full tree.
