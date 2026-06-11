# Research: sources/bpf-next/drivers/md/dm-vdo/memory-alloc.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/memory-alloc.h`
- Purpose: allocation API/macros wrapping tracked allocator.
- Important symbols/config:
  - Generic macros: `vdo_allocate`, `vdo_allocate_extended`.
  - Helpers: `vdo_allocate_cache_aligned`, `vdo_allocate_memory_nowait`, `vdo_reallocate_memory`, `vdo_duplicate_string`, `vdo_free`.
  - Ownership helper: `vdo_forget(ptr)` nulls the source pointer while returning its previous value.
- Dependencies/integration:
  - Uses `size_mul`, `struct_size`, and thread-registry definitions.
- Risks:
  - `vdo_allocate` infers element type from `PTR`; wrong pointer type yields wrong size/alignment silently.
- Study notes:
  - `vdo_forget` is widely used to make transfer/destruction explicit and reduce stale-pointer reuse.
