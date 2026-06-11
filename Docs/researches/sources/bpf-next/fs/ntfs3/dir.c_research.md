# Research: sources/bpf-next/fs/ntfs3/dir.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs3/dir.c`
- Purpose: directory/name handling for `ntfs3`: UTF-16/NLS conversions, indexed lookup, directory iteration, and directory entry counting.
- Important symbols/config:
  - String conversion: `ntfs_utf16_to_nls()`, `_utf8s_to_utf16s()`, `ntfs_nls_to_utf16()`.
  - Lookup: `dir_search_u()`.
  - Readdir pipeline: `ntfs_dir_emit()`, `ntfs_read_hdr()`, `ntfs_readdir()`.
  - Counting helpers: `ntfs_dir_count()`, `dir_is_empty()`.
  - Exports `ntfs_dir_operations`.
- Dependencies/integration:
  - Depends on index traversal APIs (`indx_*`), inode lookup (`ntfs_iget5`), NLS tables, and NTFS duplicate filename metadata.
  - Converts on-disk UTF-16 names into userspace-visible names during enumeration.
- Risks:
  - Name conversion may truncate or substitute `_` for unconvertible characters; behavior varies with the selected NLS table versus UTF-8 mode.
  - `readdir()` intentionally uses unsorted enumeration and special handling for directories modified during iteration; semantics are practical, not strictly stable/portable.
  - Type inference from directory entries is approximate unless extra inode reads occur.
- Study notes:
  - `ntfs_readdir()` is a good example of `ntfs3`’s index-root + index-allocation traversal model.
  - The comments on mutated-directory iteration are unusually detailed and explain why behavior diverges from naive POSIX expectations.
