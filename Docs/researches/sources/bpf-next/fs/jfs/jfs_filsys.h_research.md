# Research: sources/bpf-next/fs/jfs/jfs_filsys.h

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_filsys.h`
- Purpose: central filesystem constants for mount flags, sizing, reserved locations, inode numbering, and global limits.
- Important symbols/configuration: mount flags such as `JFS_DIR_INDEX`, `JFS_OS2`, `JFS_NOINTEGRITY`, `JFS_INLINELOG`; fixed sizes `PSIZE=4096`, `PBSIZE=512`, `DISIZE=512`, `IDATASIZE=256`; reserved inode numbers like `FILESYSTEM_I`, `ROOT_I`; naming limits `JFS_NAME_MAX`.
- Dependencies: used pervasively across JFS source; many other structures encode these constants directly.
- Integration role: this is effectively the on-disk contract header. Directory tree, inode map, inode serialization, and extent code all key off these values.
- Risks: changing any layout/size constant would have broad binary and on-disk consequences. Some “fixed physical block address” macros are explicitly marked as legacy/problematic in comments.
- Study notes: `JFS_DIR_INDEX` and `JFS_OS2` are the key flags for the provided directory code; `PSIZE` and `IDATASIZE` explain why dtree roots fit inline.
