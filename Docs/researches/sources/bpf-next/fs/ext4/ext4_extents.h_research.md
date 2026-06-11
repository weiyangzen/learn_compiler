# Research: sources/bpf-next/fs/ext4/ext4_extents.h

Source group: `group-003568-3baba52ee95c`
Grouped report: `Docs/researches/groups/group-003568-3baba52ee95c_research.md`

## `sources/bpf-next/fs/ext4/ext4_extents.h`
- Purpose: extents-specific on-disk format and core inline helpers for extent-tree navigation and extent state conversion.
- Important symbols/configuration:
  - On-disk extent tree types: `ext4_extent_header`, `ext4_extent`, `ext4_extent_idx`, `ext4_extent_tail`.
  - Traversal state: `ext4_ext_path`.
  - Length encoding rules: `EXT_INIT_MAX_LEN`, `EXT_UNWRITTEN_MAX_LEN`, `ext4_ext_mark_unwritten()`, `ext4_ext_is_unwritten()`, `ext4_ext_get_actual_len()`, `ext4_ext_mark_initialized()`.
  - Physical block packing: `ext4_ext_pblock()`, `ext4_idx_pblock()`, `ext4_ext_store_pblock()`, `ext4_idx_store_pblock()`.
  - Tree navigation macros: `EXT_FIRST_EXTENT`, `EXT_LAST_EXTENT`, `EXT_HAS_FREE_INDEX`, `ext_inode_hdr()`, `ext_block_hdr()`, `ext_depth()`.
- Dependencies:
  - Includes `ext4.h` and relies on ext4 block-number types, inode accessors, and buffer heads.
  - Declares interfaces implemented in extents code: `__ext4_ext_dirty()`, `ext4_ext_zeroout()`, plus KUnit-only test entry points behind `CONFIG_EXT4_KUNIT_TESTS`.
- Integration role:
  - Encodes the binary rules used by extent lookup, split, insert, truncate, and conversion paths.
  - Shared by production extents logic and the KUnit tests in `extents-test.c`, especially the unwritten/written conversion helpers.
- Risks:
  - `ee_len` is overloaded: its high bit distinguishes unwritten extents, except the `0x8000` special case. Any off-by-one or incorrect conversion here changes extent semantics.
  - Physical block packing splits 48-bit-ish values across hi/lo fields; this is easy to mishandle if types or shifts change.
  - Header/macro arithmetic is layout-sensitive; incorrect `eh_max` or tail offset handling risks checksum/tail overlap bugs.
- Study notes:
  - The key invariant is that extents are 12-byte records and the extent tail is squeezed into block slack space.
  - Understand the difference between logical range (`ee_block` + len) and physical location (`ee_start_hi/lo`) before reading split/insert code elsewhere.
  - The KUnit exports hint where extents behavior is considered tricky enough to need direct white-box testing.
