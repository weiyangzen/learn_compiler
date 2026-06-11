# Research: sources/bpf-next/mm/kmsan/hooks.c

Source group: `group-004003-9c21f5614898`
Grouped report: `Docs/researches/groups/group-004003-9c21f5614898_research.md`

## `sources/bpf-next/mm/kmsan/hooks.c`
Purpose: subsystem-facing KMSAN hooks for slab/page/vmalloc/ioremap/usercopy/DMA/USB interactions plus public poison/unpoison/check entrypoints.

Important symbols/configuration:
- Task lifecycle: `kmsan_task_create()`, `kmsan_task_exit()`.
- Allocator hooks: `kmsan_slab_alloc/free()`, `kmsan_kmalloc_large()`, `kmsan_kfree_large()`, `kmsan_alloc_page/free_page()` counterparts are in `shadow.c`.
- VM/I/O mappings: `kmsan_vunmap_range_noflush()`, `kmsan_ioremap_page_range()`, `kmsan_iounmap_page_range()`.
- Data-transfer hooks: `kmsan_copy_to_user()`, `kmsan_memmove()`, `kmsan_handle_urb()`, `kmsan_handle_dma()`, `kmsan_handle_dma_sg()`.
- Public helper APIs: `kmsan_poison_memory()`, `kmsan_unpoison_memory()`, `kmsan_check_memory()`, `kmsan_enable_current()`, `kmsan_disable_current()`.

Dependencies:
- Slab internals, user access helpers, vmalloc/vmap internals, scatterlists, DMA direction enums, USB URBs, page helpers.
- Relies on `kmsan_enter_runtime()/leave_runtime()` discipline from `kmsan.h`.

Integration role:
- Bridges real kernel state changes into shadow/origin state transitions.
- Models external agents:
  - allocators poison or zero-initialize;
  - frees poison as UAF;
  - device-to-memory paths unpoison;
  - memory-to-device or usercopy paths check for leaks;
  - vmalloc/ioremap maintain metadata mappings parallel to data mappings.

Risks:
- Runtime re-entry avoidance is critical; many hooks early-return if `kmsan_in_runtime()`.
- `kmsan_ioremap_page_range()` and `kmsan_iounmap_page_range()` do manual shadow/origin page mapping cleanup; failure handling is delicate.
- `kmsan_copy_to_user()` has dual behavior for actual user addresses vs compat/kernel addresses in overlapping address-space setups.
- DMA helpers assume lowmem via `PhysHighMem(phys)` exclusion.

Study notes:
- The slab ctor and `SLAB_TYPESAFE_BY_RCU` exceptions explain why some allocations preserve previous metadata instead of re-poisoning.
- `kmsan_disable_current()`/`enable_current()` are not runtime guards; they manipulate report suppression depth for the current task.
- `kmsan_memmove()` public hook is separate from compiler `__msan_memmove`.
