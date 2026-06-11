# Research: sources/bpf-next/fs/btrfs/delalloc-space.h

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/delalloc-space.h`
- Purpose: public interface for delalloc data/meta reservation helpers used by buffered/direct/prealloc write paths.
- Important symbols: exports the reserve/free/release API surface, notably `btrfs_check_data_free_space()`, `btrfs_delalloc_reserve_space()`, `btrfs_delalloc_reserve_metadata()`, `btrfs_delalloc_release_extents()`, and `btrfs_delalloc_shrink_extents()`.
- Integration/study notes: minimal header with forward declarations only; the meaningful contract is sequencing and ownership of `struct extent_changeset *reserved`. Readers should pair this header with `delalloc-space.c` comments, because behavior is lifecycle-heavy rather than type-heavy.
