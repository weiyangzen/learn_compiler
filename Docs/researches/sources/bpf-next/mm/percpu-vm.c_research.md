# Research: sources/bpf-next/mm/percpu-vm.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/percpu-vm.c`
- **Purpose:** Default vmalloc-backed percpu allocator backend that maps backing pages per CPU and supports chunk reclamation/depopulation.
- **Important symbols/config:** `pcpu_populate_chunk()` allocates per-CPU pages, maps them into vmalloc areas, and flushes caches; `pcpu_depopulate_chunk()` unmaps, flushes, and frees pages; `pcpu_create_chunk()` reserves vmalloc areas via `pcpu_get_vm_areas()`; `pcpu_should_reclaim_chunk()` decides when a chunk should move toward depopulation based on empty populated pages.
- **Dependencies:** Uses vmalloc/vmap APIs, cache and TLB flush helpers, per-CPU topology (`cpu_to_node`, possible CPUs), shared temporary page arrays serialized by `pcpu_alloc_mutex`, and percpu core bookkeeping/tracing.
- **Integration role:** This is the flexible backend used on normal MMU systems, enabling sparse population and reclaim of percpu chunks instead of requiring one contiguous physical block.
- **Risks:** Mapping failures require careful rollback and TLB flush; `pcpu_chunk_page()` warns on immutable/pre-mapped chunks; the temporary page array is a singleton, so callers must obey the documented mutex serialization.
- **Study notes:** The reclaim heuristic exempts the first/reserved chunks and prefers reclaim when a chunk has many empty populated pages or was already isolated. Unlike `percpu-km.c`, backing can be added and removed page-by-page.
