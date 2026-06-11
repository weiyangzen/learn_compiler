# Research: sources/bpf-next/fs/f2fs/gc.c

Source group: `group-003579-0c47a0521be8`
Grouped report: `Docs/researches/groups/group-003579-0c47a0521be8_research.md`

## `sources/bpf-next/fs/f2fs/gc.c`
- Purpose: garbage collection engine for F2FS, including background GC thread management, victim selection policies, pinned-section handling, actual migration of node/data blocks, and online resize support through forced evacuation of segment ranges.
- Important symbols: `gc_thread_func()` drives background/foreground/urgent GC scheduling; `f2fs_get_victim()` is the core victim selector with greedy/cost-benefit/age-threshold logic; `gc_node_segment()` and `gc_data_segment()` migrate live blocks from victim segments; `f2fs_gc()` is the top-level GC loop; `f2fs_resize_fs()` shrinks the filesystem by evacuating and checkpointing target sections.
- Configuration and policy: GC behavior depends on `GC_MERGE`, zoned-device support, ATGC mount option, `gc_mode`, `bggc_mode`, `migration_window_granularity`, checkpoint-disabled mode, and urgency levels. Age-based victim selection uses `atgc_management` and RB-tree candidate sets.
- Dependencies: consumes SIT/dirty-segment state, NAT/node lookups, segment allocator APIs, checkpointing, writeback, extent caches, inode lookup, and data/node movement helpers from the rest of F2FS. It also uses tracepoints and statistics counters throughout.
- Integration role: this is the allocator-cleaner side of F2FS’s log-structured design. It reclaims space, coordinates with foreground allocation pressure, respects pinned files and current segments, and feeds back into checkpointing when prefree segments must become reusable.
- Risks: correctness depends on repeatedly revalidating summaries, NAT, SIT valid maps, and live block addresses during races with writers. The code has many escape hatches for corruption (`SBI_NEED_FSCK`, invalid segment map), lock contention (`gc_lock`, per-inode GC semaphores), and partial migration. Pinned-file handling can force retries or section pinning instead of migration.
- Study notes: read in layers: thread scheduling, victim selection, per-segment migration, then top-level `f2fs_gc()`. `move_data_block()` vs `move_data_page()` is an important split: meta-mapped encrypted/block move versus page-cache-assisted migration.
