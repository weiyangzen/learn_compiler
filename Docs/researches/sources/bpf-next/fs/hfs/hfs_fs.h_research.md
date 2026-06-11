# Research: sources/bpf-next/fs/hfs/hfs_fs.h

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/hfs_fs.h`
- Purpose: main HFS internal header defining inode/superblock private state and cross-file prototypes/macros.
- Important symbols: `struct hfs_inode_info` holds catalog key, extent caches, resource-fork link, timestamps, and locks; `struct hfs_sb_info` holds MDB buffers, B-tree handles, volume bitmap, count fields, mount options, and delayed-work state; time conversion helpers translate HFS 1904-based timestamps.
- Dependencies/integration: every HFS source file uses `HFS_I()`/`HFS_SB()` accessors and exported subsystem interfaces declared here. It also defines dirty-flag bits for MDB/bitmap persistence and the `sb_bread512` helper for 512-byte HFS sectors atop arbitrary Linux block sizes.
- Risks/study notes: many fields mirror on-disk metadata but live in host endianness; correctness depends on disciplined conversion at boundaries. The header also documents that HFS directory/file counts and `next_id` are maintained as `atomic64_t` with explicit range validation elsewhere.
