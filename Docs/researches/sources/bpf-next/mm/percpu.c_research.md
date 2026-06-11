# Research: sources/bpf-next/mm/percpu.c

Source group: `group-004015-8134a4f3a0f8`
Grouped report: `Docs/researches/groups/group-004015-8134a4f3a0f8_research.md`

## `sources/bpf-next/mm/percpu.c`
- Purpose: core per-CPU allocator for static, reserved, and dynamic percpu regions. It manages `pcpu_chunk` objects split into per-CPU units, with bitmap-based suballocation and lazy page population/depopulation.
- Important symbols/config: global allocator geometry (`pcpu_unit_pages`, `pcpu_unit_size`, `pcpu_nr_units`, `pcpu_atom_size`), chunk lists/slots (`pcpu_chunk_lists`, `pcpu_free_slot`, `pcpu_sidelined_slot`, `pcpu_to_depopulate_slot`), first/reserved chunks (`pcpu_first_chunk`, `pcpu_reserved_chunk`), and backend selection via `#include "percpu-km.c"` vs `percpu-vm.c` under `CONFIG_NEED_PER_CPU_KM`.
- Allocation path: `pcpu_alloc_noprof()` normalizes size/alignment, optionally charges memcg, searches chunk slots via metadata hints (`pcpu_find_block_fit()`), allocates with `pcpu_alloc_area()`, then populates backing pages if needed. Free path is `free_percpu()` + `pcpu_free_area()`. Hints are maintained in `pcpu_block_md` via `pcpu_block_update_*()` and `pcpu_chunk_refresh_hint()`.
- Integration role: boot-time setup flows through `pcpu_setup_first_chunk()` and, on SMP, helper builders such as `pcpu_build_alloc_info()`, `pcpu_embed_first_chunk()`, and `pcpu_page_first_chunk()`. Runtime balancing is asynchronous through `pcpu_balance_workfn()` to keep enough populated free pages for atomic allocations and reclaim empty chunks/pages.
- Dependencies: heavy interaction with memblock, vmalloc, page metadata, TLB/cache flush helpers, memcg/object-cgroup hooks, tracepoints, kmemleak, and architecture-specific address translation macros (`__addr_to_pcpu_ptr`, `__pcpu_ptr_to_addr`).
- Risks/study notes: correctness depends on subtle bitmap hint invariants, slot ordering, and lock discipline (`pcpu_lock` vs `pcpu_alloc_mutex`). Atomic allocations can fail if not enough populated space exists; balancing logic tries to compensate. Memcg/accounting paths are conditional and easy to miss when tracing behavior. The first-chunk setup code is also ABI-relevant for percpu address layout and module/static percpu reachability.
