# Research: sources/bpf-next/include/linux/kfence.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kfence.h`
- Purpose: public integration header for KFENCE, the kernel heap bug detector that samples allocations into guarded pages.
- Important symbols/config: `CONFIG_KFENCE` enables real behavior; otherwise everything is stubbed. `KFENCE_POOL_SIZE` is compile-time constant-sized from `CONFIG_KFENCE_NUM_OBJECTS`. Fast-path helpers are `is_kfence_address()`, `kfence_alloc()`, and `kfence_free()`.
- Integration role: allocators and page-fault handlers hook into this API. `kfence_alloc()` is intended for allocator fast paths via a static branch and allocation gate; `kfence_handle_page_fault()` lets fault handling recognize/access-report KFENCE pool faults.
- Dependencies/risks/study notes: depends on `mm.h`, static keys, atomics, slab/page abstractions, and optionally `CONFIG_PRINTK` for object info. The comments stress performance sensitivity and heap corruption risk if KFENCE objects are treated like normal slab objects. Study the static-branch conditions and the distinction between `__kfence_*` low-level functions and the safe wrapper API.
