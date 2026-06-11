# Research: sources/bpf-next/fs/squashfs/xattr.h

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/xattr.h`
- Purpose: compile-time xattr interface shim.
- Important symbols: real declarations under `CONFIG_SQUASHFS_XATTR`; fallback inline `squashfs_read_xattr_id_table()` and `squashfs_xattr_lookup()` otherwise; `squashfs_listxattr`/`squashfs_xattr_handlers` become `NULL` in the stub case.
- Dependencies: `squashfs_read_table()` for the non-xattr-enabled fallback that still reads the table header.
- Integration role: lets the filesystem mount images with xattrs even when xattr support is disabled, while downgrading behavior.
- Risks: fallback returns `-ENOTSUPP` after reading enough to locate the xattr table, so mount code must treat that specially, which `super.c` does.
- Study notes: this header captures an important policy distinction: “xattrs present but ignored” is allowed.
