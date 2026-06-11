# Research: sources/bpf-next/fs/minix/bitmap.c

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/minix/bitmap.c`
- Purpose: Minix inode/block bitmap allocation and raw on-disk inode access.
- Important symbols/config: global `bitmap_lock` serializes bitmap mutation. Allocation/free APIs are `minix_new_block()`, `minix_free_block()`, `minix_new_inode()`, `minix_free_inode()`, plus counters `minix_count_free_blocks()` / `minix_count_free_inodes()`. Raw inode accessors are `minix_V1_raw_inode()` and `minix_V2_raw_inode()`.
- Dependencies/integration: uses `struct minix_sb_info` geometry (`s_imap`, `s_zmap`, `s_firstdatazone`, `s_nzones`, `s_ninodes`), buffer heads, bitops, and inode helpers (`new_inode`, `inode_init_owner`, `insert_inode_hash`, `mark_inode_dirty`). `minix_clear_inode()` edits on-disk inode records before bitmap free.
- Risks: block/inode number calculations are sensitive to filesystem geometry; failures log and return rather than hard-failing, so corruption may surface later. Allocation scans linearly through bitmap blocks, which is simple but not scalable.
- Study notes: `count_free()` counts zero bits in 16-bit words and explicitly ignores endianness for that purpose. `minix_new_inode()` reserves inode numbers starting at 1 and returns `-EFSCORRUPTED` if the computed index lands out of range.
