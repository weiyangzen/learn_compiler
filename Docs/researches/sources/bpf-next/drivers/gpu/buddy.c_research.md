# Research: sources/bpf-next/drivers/gpu/buddy.c

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/buddy.c`
Generic GPU buddy allocator implementation using slab-allocated `gpu_buddy_block` nodes, per-order red-black free trees split into clear/dirty classes, and augmented subtree alignment metadata to accelerate offset-aligned allocations. Key paths are `gpu_buddy_init()/fini()`, `split_block()`, `__gpu_buddy_free()`, `gpu_buddy_alloc_blocks()`, range/contiguous/offset-aligned allocation helpers, `gpu_buddy_block_trim()`, and clear-state accounting via `mm->avail`/`mm->clear_avail`; it depends on `linux/gpu_buddy.h`, rbtree augmentation, list helpers, slab/kmemleak, and optionally KUnit-aware assertions. Integration role is GPU memory block management reused by DRM; main risks are invariant-heavy merge/split undo logic, subtle `clear_avail` bookkeeping, and many `BUG_ON`/`WARN_ON` assertions that make misuse or corruption loud. Study notes: follow the header state bits, free-tree selection (`GPU_BUDDY_CLEAR_TREE` vs `DIRTY_TREE`), and the “try harder” fallback paths for fragmentation handling.
