# Research: sources/bpf-next/mm/percpu-km.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/percpu-km.c`
- **Purpose:** Contiguous kernel-memory backend for the percpu allocator, intended for `CONFIG_NEED_PER_CPU_KM` / nommu-style setups.
- **Important symbols/config:** `pcpu_create_chunk()` allocates one physically contiguous page block with `alloc_pages(order_base_2(nr_pages))`, assigns all backing pages to the chunk, and marks the chunk fully populated; `pcpu_verify_alloc_info()` requires a single allocation group and warns about wasted pages when rounded to power-of-two chunk sizes.
- **Dependencies:** Uses percpu core helpers such as `pcpu_alloc_chunk()`, `pcpu_chunk_populated()`, `pcpu_set_page_chunk()`, `pcpu_group_sizes`, and tracing/stat hooks.
- **Integration role:** Provides the simplest backend implementation: no per-page population, no vmalloc mappings, no reclaim, and direct `virt_to_page()` translation.
- **Risks:** No NUMA support, no reclaim/depopulation, and possible internal fragmentation if chunk size is not a power-of-two multiple of `PAGE_SIZE`; incompatible with `CONFIG_NEED_PER_CPU_PAGE_FIRST_CHUNK`.
- **Study notes:** The populate/depopulate hooks are effectively no-ops because the whole chunk is allocated up front; this backend is much simpler than `percpu-vm.c` but less flexible.
