# Research: sources/bpf-next/drivers/md/dm-pcache/backing_dev.c

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/backing_dev.c`
- Purpose: backing-device I/O engine for pcache, wrapping bios, mempools, and async work to read/write the slow/origin device.
- Important symbols: slab-backed pools `backing_req_cache` and `backing_bvec_cache`; lifecycle `backing_dev_start()/stop()`; request object `pcache_backing_dev_req`; async submit/completion workers `req_submit_fn()` and `req_complete_fn()`.
- Behavior/integration: supports two request types: cloned upper bio requests (`BACKING_DEV_REQ_TYPE_REQ`) and kmem-backed bios (`BACKING_DEV_REQ_TYPE_KMEM`); `backing_dev_req_create()/init()/submit()` are the main construction path used by higher cache layers.
- Risks/study notes: inflight accounting/waitqueue semantics are central to shutdown safety. `bio_map()` handles both linear and vmalloc memory, which matters because cache metadata and pmem buffers may be vmalloc-backed. Completion always routes through pcache workqueue, not bio end-io callers directly.
