# Research: sources/bpf-next/fs/exfat/balloc.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/balloc.c`
- Purpose: allocation bitmap management and discard/trim support.
- Important symbols: `exfat_load_bitmap()` finds the root-directory bitmap entry and loads all bitmap sectors into `sbi->vol_amap`; `exfat_set_bitmap()`, `exfat_clear_bitmap()`, `exfat_test_bitmap()` manipulate per-cluster allocation state; `exfat_find_free_bitmap()` scans bitmap words for a free cluster; `exfat_trim_fs()` issues `sb_issue_discard()` over contiguous free runs.
- Dependencies: relies on layout macros from `exfat_fs.h`/`exfat_raw.h`, buffer-head I/O, and `bitmap_lock` in `exfat_sb_info`.
- Integration role: allocator state is the ground truth for free/used clusters and is consumed by `fatent.c` cluster allocation/free paths.
- Risks/study notes: bitmap code is bit-width sensitive and has explicit `BITS_PER_LONG` 32/64 branches. `exfat_allocate_bitmap()` validates that clusters backing the bitmap are themselves marked allocated. `exfat_find_free_bitmap()` wraps around the bitmap and can return `EXFAT_EOF_CLUSTER` as “no space”.
