# Research: sources/bpf-next/fs/btrfs/file-item.h

Source group: `group-003536-d36eb4e89ee1`
Grouped report: `Docs/researches/groups/group-003536-d36eb4e89ee1_research.md`

## `sources/bpf-next/fs/btrfs/file-item.h`
- Purpose: public interface for the file-extent/checksum helpers implemented in `file-item.c`.
- Important symbols/configuration: `BTRFS_FILE_EXTENT_INLINE_DATA_START` marks where inline file payload begins inside `struct btrfs_file_extent_item`; `BTRFS_MAX_INLINE_DATA_SIZE()` derives the maximum inline payload from `BTRFS_MAX_ITEM_SIZE(info)`; the inline helpers compute stored inline payload length/start/serialized size.
- Dependencies: includes kernel list/block types, UAPI Btrfs tree definitions, `ctree.h`, and ordered-data declarations. Most concrete structs are forward-declared to keep compile-time coupling low.
- Integration role: this header is the narrow contract used by higher-level file code and other Btrfs subsystems for checksum lookup/insertion, extent lookup, extent-map decoding, and inode extent-range bookkeeping.
- Risks: API contracts are mostly implicit. Callers must already know alignment, transaction, and path-locking expectations from the `.c` implementation.
- Study notes: use this header as the index for the important extent/csum operations; the inline helpers clarify how inline extents are laid out on disk.
