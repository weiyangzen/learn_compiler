# Research: sources/bpf-next/fs/ntfs/unistr.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs/unistr.c`
- Purpose: Unicode/NLS string handling for the legacy NTFS driver: comparison, collation, duplication, and NLS<->UTF-16LE conversion.
- Important symbols/config:
  - Comparison/collation: `ntfs_are_names_equal()`, `ntfs_collate_names()`, `ntfs_ucsncmp()`, `ntfs_ucsncasecmp()`, `ntfs_names_are_equal()`.
  - Conversion: `ntfs_nlstoucs()`, `ntfs_ucstonls()`.
  - Allocation helpers: `ntfs_ucsndup()`, internal `ntfs_ucsnlen()`.
  - `legal_ansi_char_array` is used to reject Windows-invalid low-ASCII characters during collation.
- Dependencies/integration:
  - Tied to `struct ntfs_volume` for `nls_map`, `nls_utf8`, and `ntfs_name_cache`.
  - Uses the per-volume upcase table for case-folded comparisons.
- Risks:
  - File assumes UTF-16 data is stored little-endian throughout.
  - Conversion behavior differs between UTF-8 fast path and generic NLS table callbacks.
  - Invalid-character checks in collation only cover the low-ASCII table explicitly encoded here.
- Study notes:
  - Important split: “comparison” functions operate on on-disk UTF-16LE, while conversion functions bridge VFS-visible byte strings and NTFS names.
  - `ntfs_nlstoucs()` and `ntfs_ucstonls()` are central for name I/O and label handling.
