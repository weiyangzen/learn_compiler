# Research: sources/bpf-next/include/linux/sched/mm.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/mm.h`
Purpose: scheduler/MM boundary header for `mm_struct` lifetime, mmap layout selection, task-mm acquisition, GFP context inheritance, memalloc scopes, and membarrier hooks. It is one of the densest cross-subsystem headers in this set.
Key symbols: refcount APIs (`mmgrab()`, `mmdrop()`, `mmget()`, `mmput()`), lazy-TLB helpers, `get_task_mm()/mm_access()`, `current_gfp_context()`, `memalloc_*_save/restore()`, `might_alloc()`, `set_active_memcg()`, `membarrier_*()` helpers, and `in_vfork()`.
Integration / risks / study notes: there are important full-barrier requirements around mm refcount drops and lazy-TLB paths, explicitly tied to membarrier and context-switch correctness. The PF-flag based GFP-scope helpers are easy to misuse if scopes are not properly restored; the header also has heavy config branching for MMU, MEMCG, RT, and membarrier support.
