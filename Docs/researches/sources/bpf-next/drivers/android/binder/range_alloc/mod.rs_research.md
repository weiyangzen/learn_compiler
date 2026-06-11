# Research: sources/bpf-next/drivers/android/binder/range_alloc/mod.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/range_alloc/mod.rs`
- Purpose: top-level range allocator abstraction that switches between empty, array, and tree-backed implementations.
- Important symbols: `DescriptorState`, `Reservation`, `Allocation`, `FreedRange`, `Range<T>`, `RangeAllocator<T>`, `ReserveNewArgs`, `ReserveNew`, `ReserveNewSuccess`, `ReserveNewNeedAlloc`.
- Dependencies: delegates to `array.rs` and `tree.rs`; uses `Pid` and page size constants.
- Integration role: gives `process.rs` a single reservation API while hiding storage strategy changes and the preallocation protocol needed to avoid allocations while holding locks.
- Risks: state migration from `Impl::Array` to `Impl::Tree` must preserve all descriptors and free-space accounting; callers must respect the two-step `NeedAlloc -> make_alloc -> reserve_new` flow.
- Study notes: `TREE_THRESHOLD` is the pivot. This module is mostly control-plane glue; the interesting algorithms live in the array/tree backends.
