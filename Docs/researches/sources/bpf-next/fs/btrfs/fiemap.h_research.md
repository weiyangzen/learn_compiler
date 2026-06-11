# Research: sources/bpf-next/fs/btrfs/fiemap.h

Source group: `group-003535-9c4a2ae0abae`
Grouped report: `Docs/researches/groups/group-003535-9c4a2ae0abae_research.md`

## `sources/bpf-next/fs/btrfs/fiemap.h`
- Purpose: Minimal declaration header for the Btrfs fiemap entry point.
- Important symbols/configuration: Exposes only `btrfs_fiemap(struct inode *, struct fiemap_extent_info *, u64 start, u64 len)`.
- Dependencies: Wraps Linux `fiemap.h`; callers supply standard VFS fiemap structures.
- Integration role: Connects Btrfs inode operations or file operations to the implementation in `fiemap.c`.
- Risks: None visible here beyond the fact that the public API is thin and all semantics live in the implementation.
- Study notes: Use this only as the interface pointer; the real behavior is entirely in `fiemap.c`.
