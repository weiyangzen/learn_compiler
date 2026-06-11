# Research: sources/bpf-next/lib/xarray.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xarray.c`
- Purpose: main XArray implementation, providing lock-aware/RCU-aware indexed storage, marks, allocation semantics, range/multi-index entries, and node lifecycle management.
- Important symbols: low-level walk/store APIs `xas_load()`, `xas_store()`, `xas_find()`, `xas_find_marked()`, `xas_pause()`, memory path `xas_nomem()/__xas_nomem()`, node maintenance `xas_expand()`, `xas_delete_node()`, `xas_free_nodes()`, public wrappers like `xa_load()`, `xa_store()`, `xa_erase()`, `xa_find()`, `xa_extract()`, `__xa_alloc()`. Multi-index support adds `xas_split*()`, `xa_store_range()`, `xas_get_order()`.
- Dependencies/config: depends on `linux/xarray.h`, `radix-tree.h`, slab/bitmap/list helpers, RCU, and lock helpers. `CONFIG_XARRAY_MULTI` gates range/sibling logic; `XA_DEBUG` adds dump helpers.
- Integration role: foundational generic container used widely in the kernel as the radix-tree successor, including ID allocation, page-cache-like indexing, mark propagation, and lockless lookup patterns.
- Risks: correctness relies on subtle invariants around sibling entries, mark propagation, node `count`/`nr_values`, restart/error sentinel states, and RCU replacement with `XA_RETRY_ENTRY`. Locking mode is encoded in `xa_flags`; callers must match lock/RCU expectations exactly. Multi-index split/store paths are especially easy to regress.
- Study notes: start with the traversal model (`xa_state`, `xas_start()`, `xas_descend()`) before reading mutation paths. Then follow store/delete growth/shrink flows, then mark handling, then allocation APIs. The file is effectively a state machine over encoded internal entries.
