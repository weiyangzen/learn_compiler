# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_heap.h

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_heap.h`
- Purpose: exports heap and heap-pool APIs.
- Important symbols: create/destroy for heaps and pools, refcount get/put, size query, grow, and return-chunk helpers.
- Integration role: used by VM/IOCTL/scheduler-side code that owns heap lifetime or reacts to FW tiler allocation events.
- Study notes: API exposes only handles and GPU VAs; heap internals remain private to `panthor_heap.c`.
