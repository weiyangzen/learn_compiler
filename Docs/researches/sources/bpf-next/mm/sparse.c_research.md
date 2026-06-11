# Research: sources/bpf-next/mm/sparse.c

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/sparse.c`
- Purpose: owns core sparsemem section metadata initialization, from early “memory present” discovery to per-node memmap allocation and section activation during boot.
- Important symbols: global `mem_section` storage (flat or `CONFIG_SPARSEMEM_EXTREME` indirect roots); `section_to_node_table` for `NODE_NOT_IN_PAGE_FLAGS`; `sparse_index_init()` allocates root arrays for section descriptors on demand.
- Boot flow: `memblocks_present()` walks memblock ranges and marks sections present through `memory_present()`; `sparse_init()` groups consecutive present sections by NUMA node, then calls `sparse_init_nid()` to allocate memmap backing and `mem_section_usage`.
- Allocation helpers: `section_map_size()` defines memmap backing size and alignment; `sparse_buffer_init()/alloc()/fini()` provide a preallocated aligned buffer for section memmaps; `sparse_usage_init()` batches `mem_section_usage` allocation.
- Integration role: this file is the orchestration layer above `__populate_section_memmap()`; with `CONFIG_SPARSEMEM_VMEMMAP` that implementation comes from `sparse-vmemmap.c`, otherwise a direct allocator here is used.
- Risks/study notes: boot-time state is temporarily encoded in `section_mem_map` via `sparse_encode_early_nid()` and later overwritten, so ordering matters; failure in `sparse_init_nid()` zeroes uninitialized sections to keep the model consistent; `__highest_present_section_nr` exists to bound later scans.
