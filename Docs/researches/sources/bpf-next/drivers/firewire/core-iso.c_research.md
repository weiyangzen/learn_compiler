# Research: sources/bpf-next/drivers/firewire/core-iso.c

Source group: `group-001286-e784f6af298b`
Grouped report: `Docs/researches/groups/group-001286-e784f6af298b_research.md`

## `sources/bpf-next/drivers/firewire/core-iso.c`
- Purpose: provides generic isochronous buffer/context helpers plus client-side IRM channel/bandwidth management.
- Important symbols: buffer APIs `fw_iso_buffer_alloc()`, `fw_iso_buffer_map_dma()`, `fw_iso_buffer_init()`, `fw_iso_buffer_destroy()`, `fw_iso_buffer_lookup()`; context APIs `__fw_iso_context_create()`, `fw_iso_context_destroy/start/queue/queue_flush/flush_completions/stop()`; resource allocator `fw_iso_resource_manage()`.
- Dependencies: controller-specific DMA/context operations come from `struct fw_card_driver`; channel/bandwidth management uses `fw_run_transaction()` against CSR registers on the IRM.
- Integration role: underpins both kernel-internal protocols and the cdev isochronous ABI. It abstracts controller-specific DMA engines while keeping common lifetime, tracepoint, and IRM allocation logic in one place.
- Risks: buffer pages are noncontiguous and DMA-mapped per page; callers must use `fw_iso_buffer_lookup()` rather than assume linear DMA addresses. `fw_iso_buffer_lookup()` returns `0` when not found, which collides with a valid “first byte” style offset convention if a completion ever lands exactly at page base; current check requires `offset > 0`.
- Concurrency/lifecycle: `fw_iso_context_flush_completions()` and `fw_iso_context_stop()` explicitly guard against deadlocking by being called from the context’s own work item. Both may sleep.
- Study notes: allocation prefers `GFP_DMA32`; comments explain why workqueues for isoc paths are configured high-priority and freezable elsewhere. Channel masks use logical channel numbering, while lower-level CSR representation is endian/reversed-bit aware inside `manage_channel()`.
