# Research: sources/bpf-next/fs/squashfs/dir.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/dir.c`
- Purpose: directory iteration (`readdir`) implementation.
- Important symbols: `get_dir_index_using_offset()` uses optional on-disk directory indexes to seek close to `ctx->pos`; `squashfs_readdir()` emits synthetic `"."` and `".."`, then reads directory headers and entries from metadata.
- Dependencies: `squashfs_read_metadata()`, inode-private fields in `squashfs_inode_info`, VFS `dir_emit()`.
- Integration role: file operations for directories via `squashfs_dir_ops`.
- Risks: the external `ctx->pos` is intentionally offset by 3 from on-disk layout due to synthetic entries; broken size/type/count validation falls back to logging and returning 0, which hides hard errors from user space.
- Study notes: directory entries are grouped under headers carrying shared start-block and inode-number bases for compression efficiency.
