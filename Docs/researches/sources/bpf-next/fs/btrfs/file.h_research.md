# Research: sources/bpf-next/fs/btrfs/file.h

Source group: `group-003536-d36eb4e89ee1`
Grouped report: `Docs/researches/groups/group-003536-d36eb4e89ee1_research.md`

## `sources/bpf-next/fs/btrfs/file.h`
- Purpose: declarations for the major file-operation helpers exported from `file.c`.
- Important symbols/configuration: exposes the main mutators and entry points such as `btrfs_sync_file()`, `btrfs_drop_extents()`, `btrfs_replace_file_extents()`, `btrfs_mark_extent_written()`, `btrfs_do_write_iter()`, `btrfs_dirty_folio()`, `btrfs_check_nocow_lock()`, `btrfs_find_delalloc_in_range()`, `btrfs_write_check()`, and `btrfs_buffered_write()`, plus the global `btrfs_file_operations`.
- Dependencies: only lightweight type includes plus forward declarations for inode/file/path/transaction-related structs.
- Integration role: defines the callable surface between `file.c` and the rest of Btrfs, especially for writeback, extent replacement, and fsync coordination.
- Risks: like `file-item.h`, correctness depends on unwritten contracts around locking, transaction lifetime, and range alignment that are not described in the header itself.
- Study notes: this header is a good map of which helpers are intended to be reused outside `file.c`; compare it with `file-item.h` to separate high-level file operation orchestration from low-level extent/csum item manipulation.
