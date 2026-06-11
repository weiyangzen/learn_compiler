# Research: sources/bpf-next/drivers/android/binder/range_alloc/array.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/range_alloc/array.rs`
- Purpose: small-footprint allocator for Binder mmap buffer reservations when the number of active ranges is low.
- Important symbols: `ArrayRangeAllocator<T>` stores sorted allocated ranges only; `find_empty_range` finds insertion gaps; `reserve_new`, `reservation_abort`, `reservation_commit`, and `reserve_existing` implement the reservation lifecycle; `EmptyArrayAlloc` preallocates backing storage.
- Dependencies: uses shared `Range`, `DescriptorState`, and `FreedRange` from `range_alloc/mod.rs`.
- Integration role: initial allocator implementation inside `RangeAllocator`; `Process` indirectly uses it for transaction buffer reservation/free flows.
- Risks: linear scans are intentional but only safe performance-wise for small counts; page-range reclamation math in `reservation_abort` is easy to get wrong at partial-page boundaries.
- Study notes: `free_oneway_space` enforces async-space budgeting; spam detection is heuristic and keyed by `Pid`, not a separate map.
