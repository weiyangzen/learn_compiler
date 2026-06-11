# Research: sources/bpf-next/lib/objpool.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/objpool.c`
Purpose: lockless object-pool initializer/finalizer for ring-array-based per-CPU MPMC/FIFO pools.
Important symbols: `objpool_init()` validates limits, rounds object size, computes per-slot capacity, allocates `cpu_slots`, initializes per-CPU slots, and seeds `refcount`; helpers `objpool_init_percpu_slot()` and `objpool_init_percpu_slots()` allocate slot storage plus inline objects, optionally calling `objinit`; teardown uses `objpool_fini_percpu_slots()`, `objpool_free()`, `objpool_drop()`, and `objpool_fini()`.
Dependencies: `linux/objpool.h` for public layout and runtime ops like `objpool_pop()`, plus `kmalloc`, `vmalloc`, percpu/cpu topology, and `refcount_t`.
Integration role: setup/teardown side of a per-CPU pooled object allocator; actual push/pop fast paths live elsewhere.
Risks: partial initialization failure after some per-CPU slot allocations returns immediately, leaving cleanup to caller path through `objpool_fini_percpu_slots()`; object distribution across CPUs is integer-divided and may be uneven; `objpool_drop()` frees the pool only when the last ref disappears.
Study notes: note the allocation strategy: slot metadata and backing objects are contiguous, usually via `vmalloc`, falling back to NUMA-aware `kmalloc_node`.
