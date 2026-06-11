# Research: sources/bpf-next/drivers/android/binder/range_alloc/tree.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/range_alloc/tree.rs`
- Purpose: scalable allocator for Binder mmap buffers once active ranges exceed the small-array threshold.
- Important symbols: `TreeRangeAllocator<T>` maintains `tree` of all descriptors and `free_tree` indexed by `(size, offset)` for best-fit lookup; `Descriptor<T>` stores size/offset plus optional allocated state; `ReserveNewTreeAlloc` and `FromArrayAllocs` pre-reserve RB-tree nodes.
- Dependencies: shares `DescriptorState`, `FreedRange`, and `Range` with `mod.rs`; relies on kernel RB-tree reservations.
- Integration role: replaces the array allocator transparently when fragmentation/count grows, while preserving oneway-space accounting and allocation metadata.
- Risks: free-range coalescing in `reservation_abort` is subtle, especially page-boundary expansion for `FreedRange`; dual-tree consistency (`tree` vs `free_tree`) must never diverge.
- Study notes: read `from_array` for migration, `reserve_new` for best-fit allocation, and `reservation_abort` for merge logic. The extra stored `FreeNodeRes` enables state flips without allocating under lock.
