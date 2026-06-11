# Research: sources/bpf-next/drivers/connector/cn_queue.c

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/connector/cn_queue.c`
Callback registry and lifetime-management layer for connector IDs. Key logic includes `cn_queue_alloc_callback_entry()`, `cn_queue_add_callback()`, `cn_queue_del_callback()`, `cn_queue_alloc_dev()`, and `cn_queue_free_dev()`, using a spinlocked list plus refcounting to keep callbacks alive during dispatch; it depends on list, spinlock, refcount, and slab helpers. Integration role is to back `cn_add_callback()`/`cn_del_callback()` with duplicate-ID rejection and delayed destruction until in-flight users drop references. Study note: `cn_queue_free_dev()` busy-waits with `msleep(1000)` until refcount drains, acceptable for module teardown but not elegant for latency-sensitive shutdown.
