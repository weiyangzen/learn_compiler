# Research: sources/bpf-next/fs/fat/fatent.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/fatent.c`
- Purpose: low-level FAT table entry access, mutation, allocation/free scanning, free-space counting, and TRIM support across FAT12/16/32 variants.
- Important symbols: `struct fatent_operations` abstracts per-format access; `fat_ent_access_init()` selects `fat12_ops`/`fat16_ops`/`fat32_ops`; `fat_ent_read()` and `fat_ent_write()` are the primary entry APIs; `fat_alloc_clusters()` and `fat_free_clusters()` manage chain allocation/freeing; `fat_count_free_clusters()` and `fat_trim_fs()` scan free entries with readahead.
- Dependencies: uses superblock geometry from `msdos_sb_info`, metadata dirty tracking (`mmb_mark_buffer_dirty`), discard support via `sb_issue_discard()`, and cluster-to-block conversion via `fat_clus_to_blknr()`.
- Integration role: this file is the only visible layer that understands the FAT table bit encoding itself. Higher layers such as `cache.c`, `misc.c`, `inode.c`, and directory creation all build on these primitives.
- Risks: FAT12 handling is special and protected by a global `fat12_entry_lock` because entries straddle bytes; write paths must mirror updates across all FAT copies; allocation/freeing updates `free_clusters`/`prev_free` heuristically and incorrect sync could desynchronize FSINFO.
- Study notes: read the variant ops tables first, then `fat_ent_read()`/`fat_ent_write()`, then allocator/free paths. The readahead helper `fatent_ra` is only for whole-table scans, not normal cluster-chain traversal.
