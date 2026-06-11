# Research: sources/bpf-next/rust/kernel/alloc/layout.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/alloc/layout.rs`
Purpose: `ArrayLayout<T>` is a stricter layout helper for `[T; len]`, encoding the invariant `len * size_of::<T>() <= isize::MAX`.
Important symbols: `empty`, checked `new`, unsafe `new_unchecked`, `len`, `is_empty`, `size`, and `From<ArrayLayout<T>> for core::alloc::Layout`.
Dependencies/integration: used by `kvec` to validate capacities and convert element counts into allocator-compatible byte layouts.
Risks/study notes: the entire safety story for vector capacity math depends on this type; `size()` itself is unchecked multiplication, so it is only sound because constructors enforce the invariant up front.
