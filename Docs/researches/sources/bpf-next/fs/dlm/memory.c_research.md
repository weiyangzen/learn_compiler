# Research: sources/bpf-next/fs/dlm/memory.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/memory.c`
- Purpose: central slab-cache creation/destruction and typed alloc/free wrappers for DLM core objects.
- Important symbols: caches `writequeue_cache`, `mhandle_cache`, `msg_cache`, `lkb_cache`, `rsb_cache`, `cb_cache`; `dlm_memory_init()` / `dlm_memory_exit()`.
- Dependencies: cache constructors from `lowcomms` and `midcomms`; AST callback objects from `ast.h`; RCU-delayed frees for `dlm_rsb` and `dlm_lkb`.
- Integration role: gives the subsystem uniform allocation sites and encapsulates special teardown rules such as freeing LVBs and user args under RCU callbacks.
- Risks: many allocators use `GFP_ATOMIC`, so sustained memory pressure can fail message/lock allocation; `dlm_memory_exit()` depends on `rcu_barrier()` before cache destruction.
- Study notes: `dlm_free_lkb()` handles embedded userspace state for user-owned locks, which is ABI-relevant for `user.c`.
