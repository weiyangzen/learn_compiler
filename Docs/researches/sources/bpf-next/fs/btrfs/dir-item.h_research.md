# Research: sources/bpf-next/fs/btrfs/dir-item.h

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/dir-item.h`
- Purpose: declares directory/xattr item helpers and the name hash function.
- Important symbols: lookup/insert/delete APIs plus inline `btrfs_name_hash()` using `crc32c((u32)~1, name, len)`.
- Study notes: this header is mostly a narrow ABI surface; the only embedded policy is the directory hash choice. It is useful when tracing callers that distinguish `DIR_ITEM`, `DIR_INDEX`, and `XATTR_ITEM` operations.
