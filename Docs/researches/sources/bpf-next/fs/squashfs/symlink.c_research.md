# Research: sources/bpf-next/fs/squashfs/symlink.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/symlink.c`
- Purpose: read symlink contents from inode-table metadata.
- Important symbols: `squashfs_symlink_read_folio()` walks metadata blocks manually via cache entries; `squashfs_symlink_aops`; `squashfs_symlink_inode_ops`.
- Dependencies: metadata cache, page mapping, `page_get_link`.
- Integration role: symlink targets are stored inline in metadata rather than separate data blocks, so this is a specialized read path distinct from regular files.
- Risks: uses `kmap_local_folio()` inside a loop and intentionally avoids `squashfs_read_metadata()` because that helper may sleep. Symlink length is already capped in `inode.c`.
- Study notes: if target data crosses metadata-block boundaries, it repeatedly reacquires cache entries.
