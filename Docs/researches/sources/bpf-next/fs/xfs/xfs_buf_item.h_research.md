# Research: sources/bpf-next/fs/xfs/xfs_buf_item.h

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_buf_item.h`
- Purpose: declares buffer log item flags, structure layout, and exported helpers for buffer logging.
- Important symbols: `XFS_BLI_*` flags encode hold/dirty/stale/logged/inode/ordered states; `struct xfs_buf_log_item` embeds `struct xfs_log_item`, refcount, format array pointer, and inline `__bli_format`.
- Dependencies/configuration: quota I/O completion hook is conditional on `CONFIG_XFS_QUOTA`; header assumes kernel-only consumers.
- Integration role: common contract between transaction code, buffer logging, recovery, and memory-buffer helpers.
- Study notes: `bli_formats` may point either to the embedded `__bli_format` or dynamic storage; callers must respect `bli_format_count`.
