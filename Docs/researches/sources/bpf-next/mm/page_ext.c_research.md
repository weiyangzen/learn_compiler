# Research: sources/bpf-next/mm/page_ext.c

Source group: `group-004013-a61a5a544070`
Grouped report: `Docs/researches/groups/group-004013-a61a5a544070_research.md`

## `sources/bpf-next/mm/page_ext.c`

Purpose: optional per-page extension storage layer that lets subsystems attach metadata to pages without enlarging `struct page`.

Important symbols/configuration:
- `page_ext_ops[]` registers clients such as page owner, idle tracking, alloc tagging, page-table check, and IOMMU debug pagealloc.
- `invoke_need_callbacks()` decides whether page-ext memory is needed at all and assigns per-client offsets into each `struct page_ext` record.
- `page_ext_size` is the computed bytes per page; `total_usage` tracks total allocated backing memory.
- Lookup API is `page_ext_lookup`, `page_ext_get`, `page_ext_from_phys`, `page_ext_put`.
- Flatmem path stores `pgdat->node_page_ext`; sparsemem path stores per-section encoded bases in `mem_section->page_ext`.
- Sparsemem uses `PAGE_EXT_INVALID` plus RCU and hotplug notifier `page_ext_callback` to safely invalidate/free metadata on memory offline.

Dependencies/integration:
- Relies on memory-model-specific infrastructure: `CONFIG_SPARSEMEM` vs flatmem, `memblock`, `vmalloc`, hotplug notifiers, `pfn_valid`, `pfn_to_online_page`, and RCU.
- Clients consume offsets published through `struct page_ext_operations`; initialization callbacks run after allocation.
- Early boot behavior is influenced by `early_page_ext` boot param and `CONFIG_MEM_ALLOC_PROFILING_DEBUG`.

Risks:
- Availability is conditional: callers must handle `NULL` from lookup/get even for valid pages, especially during early boot and hotplug transitions.
- Sparsemem stores offset-adjusted pointers rather than raw allocation bases; freeing/invalidation paths are easy to misread without following the base arithmetic.
- Hot-remove safety depends on the three-step invalidate, `synchronize_rcu()`, then free sequence.
- Memory overhead can be large because allocation is effectively per-page across nodes/sections once any enabled client requests it.

Study notes:
- The file is mostly infrastructure plumbing; the key mental model is “compute one shared extension layout, allocate backing storage per node/section, expose RCU-protected lookup.”
- Compare flatmem and sparsemem lookup/allocation paths; that split explains most of the complexity.
