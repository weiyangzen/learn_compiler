# Research: sources/bpf-next/fs/ext4/migrate.c

Source group: `group-003573-565b9cc79445`
Grouped report: `Docs/researches/groups/group-003573-565b9cc79445_research.md`

## `sources/bpf-next/fs/ext4/migrate.c`
Purpose: block-mapping format migration for ext4 inodes. It converts classic indirect block mappings to extents (`ext4_ext_migrate`) and supports a narrow reverse path from very simple extent trees back to `i_data[]` (`ext4_ind_migrate`).

Important symbols/configuration:
- `struct migrate_struct` tracks the currently coalesced logical/physical range while walking old mappings.
- Extent-building helpers:
  - `update_extent_range()`, `update_ind_extent_range()`, `update_dind_extent_range()`, `update_tind_extent_range()` walk direct/indirect trees and aggregate contiguous mappings.
  - `finish_range()` materializes one aggregated range into a temp inode’s extent tree via `ext4_ext_insert_extent()`.
- Cleanup helpers:
  - `free_ind_block()`, `free_dind_blocks()`, `free_tind_blocks()` free old indirect metadata after successful migration.
  - `free_ext_block()` / `free_ext_idx()` free extent index metadata on rollback.
- Swap step: `ext4_ext_swap_inode_data()` copies extent-root data from the temp inode into the real inode and frees old indirect metadata.
- Reverse conversion: `ext4_ind_migrate()` only supports depth-0, at-most-one-extent cases and rejects bigalloc.

Dependencies:
- Depends on ext4 extent APIs (`ext4_find_extent`, `ext4_ext_insert_extent`, `ext4_ext_tree_init`, `ext4_ext_check_inode`), journaling credit management, inode state/flags, and `ext4_free_blocks`.
- Uses `i_data_sem` and writeback exclusion helpers to serialize against concurrent block mapping changes.

Integration role:
- `ext4_ext_migrate()` is a transactional rewrite path: create hidden temp inode -> rebuild mapping as extents -> atomically swap inode mapping state -> free old indirect metadata -> reset temp inode for deletion.
- It explicitly disables fast commit eligibility for the transaction because the mapping rewrite is not replayed through fast commit.
- `ext4_ind_migrate()` is the inverse compatibility path for trivial files only.

Risks:
- Migration can fail with `-EAGAIN` if concurrent block allocation clears `EXT4_STATE_EXT_MIGRATE`; the code expects racing allocators to invalidate the attempt.
- Credit management is incremental; missed journal credit estimation would be dangerous, so the code repeatedly uses `ext4_journal_ensure_credits()` / `ext4_datasem_ensure_credits()`.
- Reverse migration is intentionally narrow and rejects most real extent shapes (`eh_depth != 0`, more than one extent, bigalloc, large physical block numbers).
- Temp inode checksum seed is temporarily overridden to preserve correct metadata checksum generation, then restored; that is subtle and easy to overlook.

Study notes:
- For forward migration, follow: `ext4_ext_migrate()` -> `update_*_extent_range()` -> `finish_range()` -> `ext4_ext_swap_inode_data()`.
- The migration does not rewrite file data, only metadata layout and ownership/accounting around metadata blocks.
- Watch the distinction between freeing data blocks vs freeing only mapping metadata blocks; this file mostly preserves data ownership and only re-encodes mapping.
