# Research: sources/bpf-next/lib/genalloc.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/genalloc.c`
- Purpose: lockless bitmap-based allocator for special-purpose memory pools outside normal `kmalloc`/page alloc paths.
- Important symbols: low-level atomic bitmap helpers `set_bits_ll()` / `clear_bits_ll()` and `bitmap_set_ll()` / `bitmap_clear_ll()`; pool lifecycle APIs `gen_pool_create()`, `gen_pool_add_owner()`, `gen_pool_destroy()`; allocation/free paths `gen_pool_alloc_algo_owner()` and `gen_pool_free_owner()`; placement algorithms such as `gen_pool_first_fit`, `gen_pool_first_fit_align`, `gen_pool_fixed_alloc`, and `gen_pool_best_fit`.
- Dependencies: RCU list traversal, atomic counters, bitmap helpers, devres/device-tree integration, and `struct gen_pool` / `struct gen_pool_chunk` from `<linux/genalloc.h>`.
- Integration role: used by subsystems that manage device memory, reserved carveouts, DMA-capable regions, or uncached pools while still needing generic allocation semantics.
- Risks: lockless operation can livelock under contention; NMI safety depends on `CONFIG_ARCH_HAVE_NMI_SAFE_CMPXCHG`; `gen_pool_destroy()` uses `BUG_ON()` if any bits remain allocated; address validity checks in free paths are fatal on misuse.
- Study notes: chunks are linked under `pool->lock` but read via RCU, and free space is tracked separately with `chunk->avail`; the file also exposes managed-device creation (`devm_gen_pool_create`) and phandle lookup (`of_gen_pool_get`).
