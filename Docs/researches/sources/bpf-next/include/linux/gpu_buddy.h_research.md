# Research: sources/bpf-next/include/linux/gpu_buddy.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpu_buddy.h`
- Purpose: public API and data layout for a GPU-oriented buddy allocator managing address-space blocks.
- Important symbols/config: allocation flags (`GPU_BUDDY_RANGE_ALLOCATION`, `TOPDOWN`, `CONTIGUOUS`, `CLEAR_ALLOCATION`, `CLEARED`, `TRIM_DISABLE`); `enum gpu_buddy_free_tree` separates clear vs dirty free trees; `struct gpu_buddy_block` packs offset/state/clear/order into `header` and embeds tree/list linkage; `struct gpu_buddy` tracks roots, free trees, chunk size, total size, available bytes, and clear-available bytes.
- Dependencies/integration: depends on rbtree/list/slab primitives; API offers `gpu_buddy_init/fini`, allocate, trim, clear reset, free single/list, and debug print helpers.
- Risks: header bit layout is part of the allocator’s internal ABI; callers own `block->link` only while allocated; locking is explicitly left to users, so misuse can corrupt trees.
- Study notes: inline helpers expose the encoded header format and size math; `GPU_BUDDY_MAX_ORDER` assumes minimum chunk size is 4K.
