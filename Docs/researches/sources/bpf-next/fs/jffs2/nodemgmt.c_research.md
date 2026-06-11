# Research: sources/bpf-next/fs/jffs2/nodemgmt.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/nodemgmt.c`
- Purpose: space reservation, next-eraseblock selection, reservation completion, and node obsoletion/accounting for JFFS2 writes and GC.
- Important symbols: `jffs2_reserve_space()`, `jffs2_reserve_space_gc()`, `jffs2_do_reserve_space()`, `jffs2_find_nextblock()`, `jffs2_close_nextblock()`, `jffs2_add_physical_node_ref()`, `jffs2_mark_node_obsolete()`, `jffs2_thread_should_wake()`.
- Key configuration/behavior: honors reserved-pool policy via `jffs2_rp_can_write()` and `mount_opts.rp_size`; differentiates `ALLOC_NORMAL`, `ALLOC_DELETION`, and GC reservation paths; summary support changes end-of-block handling through `jffs2_sum_*`.
- Dependencies: heavy coupling to `jffs2_sb_info` block/accounting fields, list heads, `erase_completion_lock`, `alloc_sem`, MTD I/O wrappers, summary code, write-buffer helpers, and GC entry points.
- Integration role: this is the central allocator/state machine between higher-level writers (`write.c`), mount-time accounting (`scan.c`), summary emission (`summary.c`), and media-specific buffering (`wbuf.c`).
- Risks: lock ordering is subtle (`alloc_sem`, `erase_completion_lock`, `erase_free_sem`); many early returns must preserve semaphore state; `jffs2_mark_node_obsolete()` mutates both flash metadata and in-memory lists/accounting, so mis-accounting or stale refs would be catastrophic.
- Study notes: track the lifecycle of `nextblock`, the distinction between `dirty_size` and `wasted_size`, and when nodes move between `clean_list`, `dirty_list`, `very_dirty_list`, `erase_pending_list`, and `erasable_pending_wbuf_list`.
