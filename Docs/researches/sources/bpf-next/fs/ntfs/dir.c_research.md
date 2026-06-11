# Research: sources/bpf-next/fs/ntfs/dir.c

Source group: `group-003631-5264ad7f2529`
Grouped report: `Docs/researches/groups/group-003631-5264ad7f2529_research.md`

## `sources/bpf-next/fs/ntfs/dir.c`
- Purpose: directory lookup, iteration, emptiness check, open/release, and fsync for NTFS directories. It handles both `$INDEX_ROOT` and `$INDEX_ALLOCATION` for the `$I30` filename index.
- Important symbols: `I30`, `ntfs_lookup_inode_by_name()`, `ntfs_filldir()`, `ntfs_readdir()`, `ntfs_check_empty_dir()`, `ntfs_dir_fsync()`, `ntfs_dir_ops`, plus per-file iterator state in `struct ntfs_file_private` and readahead bookkeeping in `struct ntfs_index_ra`.
- Dependencies: MFT mapping/search (`map_mft_record`, `ntfs_attr_lookup`, `ntfs_attr_get_search_ctx`), index helpers (`ntfs_index_iget`, `ntfs_index_ctx_get`, `ntfs_index_walk_down`, `ntfs_index_next`, `ntfs_index_entry_inconsistent`), name collation/comparison (`ntfs_are_names_equal`, `ntfs_collate_names`), reparse classification, folio/page-cache APIs, and VFS dir emit APIs.
- Integration role: `ntfs_lookup_inode_by_name()` is the low-level name-to-MFT resolver used by higher-level lookup; `ntfs_readdir()` walks index entries in collation order and feeds VFS via `dir_emit`; `ntfs_dir_fsync()` also flushes parent directory index inodes and related NTFS metadata.
- Risks: the root-index and child-index search loops are nearly duplicated, so fixes must be applied twice; lookup relies on careful bounds checking and MST fixups, so any missed invariant becomes corruption-sensitive. `ntfs_readdir()` intentionally converts internal errors into end-of-iteration behavior, which can mask failures from callers. The readahead range merge logic around `start_index - 1 == index` looks suspicious for `unsigned long` and is worth close review.
- Study notes: follow the lookup path in order: `$INDEX_ROOT` scan, optional cached case-insensitive match in `struct ntfs_name`, descend into `$INDEX_ALLOCATION`, then return either exact match or cached case-insensitive result. For iteration, note how `file->private_data` stores a copied index key so a later call can resume with `ntfs_index_lookup()` instead of restarting linearly.
