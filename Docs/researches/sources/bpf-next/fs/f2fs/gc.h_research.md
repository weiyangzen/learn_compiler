# Research: sources/bpf-next/fs/f2fs/gc.h

Source group: `group-003579-0c47a0521be8`
Grouped report: `Docs/researches/groups/group-003579-0c47a0521be8_research.md`

## `sources/bpf-next/fs/f2fs/gc.h`
- Purpose: GC-local constants, lightweight structs, and inline helpers used by `gc.c` and related code.
- Important symbols/configuration: sleep-time defaults for normal and zoned devices, ATGC thresholds (`DEF_GC_THREAD_AGE_*`), free/invalid block thresholds, pinned-file failure thresholds, and `NR_GC_CHECKPOINT_SECS`. Structs include `f2fs_gc_kthread`, `gc_inode_list`, and `victim_entry`.
- Dependencies: expects `struct f2fs_sb_info`, free-segment accounting, section/segment geometry helpers, and block-count helpers to exist in the wider F2FS codebase.
- Integration role: centralizes GC tuning knobs and policy helpers like `free_user_blocks()`, `has_enough_invalid_blocks()`, and `need_to_boost_gc()`, so runtime GC code can stay policy-driven rather than hardcoding thresholds.
- Risks: these helpers encode policy assumptions directly into reclaim behavior. Threshold changes alter when GC wakes, how aggressively it runs on zoned devices, and when free-space pressure is considered severe.
- Study notes: this header is small but high leverage. The constants explain many “why now?” decisions in `gc.c`, especially boost/no-GC transitions and ATGC candidate filtering.
