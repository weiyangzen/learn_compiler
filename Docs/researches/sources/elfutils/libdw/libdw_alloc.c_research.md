# Research: sources/elfutils/libdw/libdw_alloc.c

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/libdw_alloc.c`
Purpose: thread-aware arena allocation for libdw-owned long-lived objects plus OOM handler plumbing. Important symbols: TLS `thread_id`, atomic `next_id`, `__libdw_alloc_tail`, `__libdw_thread_tail`, `__libdw_allocate`, `dwarf_new_oom_handler`, `__libdw_oom`; storage is sharded per thread in `dbg->mem_tails` under `mem_rwl`. Dependencies/integration: backs `libdw_alloc` macros in `libdwP.h`; helgrind annotations document synchronization intent. Risks/study notes: thread IDs monotonically increase process-wide, so a long-lived process with many short-lived threads can grow `mem_tails`; allocations are never individually freed.
