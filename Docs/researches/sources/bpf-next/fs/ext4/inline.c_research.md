# Research: sources/bpf-next/fs/ext4/inline.c

Source group: `group-003571-8c72ccf30f4c`
Grouped report: `Docs/researches/groups/group-003571-8c72ccf30f4c_research.md`

## `sources/bpf-next/fs/ext4/inline.c`
- Purpose: implements ext4 inline-data support, where small file payloads and tiny directories live inside the inode body plus the `system.data` xattr instead of separate data blocks.
- Core size/layout symbols: `EXT4_MIN_INLINE_DATA_SIZE` is the inode `i_block[]` payload budget; `EXT4_INLINE_DOTDOT_*` define the compact inline-dir encoding for `.` / `..`; `ext4_get_max_inline_size()` and `get_max_inline_xattr_value_size()` compute current capacity from inode/xattr layout.
- Important state/flags: `EXT4_I(inode)->i_inline_off` and `i_inline_size` track where inline xattr data starts and total inline bytes; inode flags/states toggled include `EXT4_INODE_INLINE_DATA`, `EXT4_INODE_EXTENTS`, `EXT4_STATE_MAY_INLINE_DATA`, and `EXT4_STATE_XATTR`.
- Read/write path: `ext4_read_inline_data()` and `ext4_write_inline_data()` split access between `raw_inode->i_block` and the xattr value area; `ext4_readpage_inline()`, `ext4_generic_write_inline_data()`, and `ext4_write_inline_data_end()` integrate inline storage with folios, journaling, and normal write_begin/write_end flows.
- Conversion path: `ext4_convert_inline_data_to_extent()`, `ext4_da_convert_inline_data_to_extent()`, and `ext4_convert_inline_data_nolock()` migrate inline contents into normal extent/block-backed storage when writes outgrow inline capacity or directory insertion needs a real block.
- Directory-specific logic: inline dirs store parent inode in the first inline bytes and synthesize `.` / `..` during iteration. `ext4_try_add_inline_entry()`, `ext4_find_inline_entry()`, `ext4_delete_inline_entry()`, `ext4_read_inline_dir()`, and `ext4_inlinedir_to_tree()` adapt lookup, insert, delete, readdir, and htree loading to the compact format.
- Dependencies/integration: tightly coupled with ext4 xattr helpers (`ext4_xattr_ibody_*`), journaling (`ext4_journal_*`, orphan handling), extent/block mapping, folio helpers, and directory validation (`ext4_check_dir_entry`, `ext4_check_all_de`).
- Visible integrity checks: rejects inline xattrs that point to external xattr inodes, bounds-checks xattr parsing, validates inline dir entries before conversion, rejects inline size larger than `PAGE_SIZE`, and restores inline data on failed conversion attempts.
- Risks: concurrency is subtle around `xattr_sem` and `i_data_sem`; conversion failure paths rely on orphan handling and restoration to avoid silent loss; inline-dir offsets are easy corruption points because `.` is synthesized while `..` is partially stored; capacity can shrink when unrelated xattrs are added, so code repeatedly re-discovers inline state before updating.
