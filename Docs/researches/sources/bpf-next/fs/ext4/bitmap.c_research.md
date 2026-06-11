# Research: sources/bpf-next/fs/ext4/bitmap.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/bitmap.c`
- Purpose and integration: low-level bitmap utilities and checksum helpers for ext4 inode/block bitmaps.
- Important symbols/config: `ext4_count_free()` uses `memweight()` to count unset bits; `ext4_inode_bitmap_csum_verify/set()` and `ext4_block_bitmap_csum_verify/set()` compute and store metadata checksums using `ext4_chksum()` and descriptor checksum fields, with support for high 16-bit checksum extensions when descriptor size allows.
- Risks and study notes: checksum width depends on descriptor size, so partial-field behavior matters for compatibility. This file is small but security/integrity relevant because higher-level bitmap validation trusts these helpers.
