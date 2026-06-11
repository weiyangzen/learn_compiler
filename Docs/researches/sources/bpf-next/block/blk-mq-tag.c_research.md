# Research: sources/bpf-next/block/blk-mq-tag.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-mq-tag.c`
- Purpose: scalable bitmap-based driver-tag allocator with support for reserved tags, shared-tag fairness, busy iteration, and teardown under SRCU.
- Important symbols: `__blk_mq_tag_busy()`, `__blk_mq_tag_idle()`, `blk_mq_get_tag()`, `blk_mq_put_tag()`, `blk_mq_tagset_busy_iter()`, `blk_mq_init_tags()`, `blk_mq_free_tags()`, `blk_mq_unique_tag()`.
- Allocation behavior: normal vs reserved tags use different `sbitmap_queue`s. Blocking allocation loops run the hardware queue, prepare to wait, sleep, then remap `ctx/hctx/tags` because CPU-to-hctx mapping may have changed while sleeping.
- Fairness/shared tags: active queue count is tracked in `tags->active_queues`; wake batch is recalculated when a queue becomes busy/idle. Shared-tag activity uses `QUEUE_FLAG_HCTX_ACTIVE` on the request queue rather than hctx-local state.
- Iteration APIs: several bitmap walkers expose “all requests”, “started busy requests in a tag set”, or “requests on a queue/hctx”, with reference taking and SRCU protection where needed.
- Lifetime: `blk_mq_free_tags()` frees bitmap state immediately but defers freeing request pages via `call_srcu()` if static request pages were allocated.
- Risks: tag allocation can succeed and still be thrown away if the destination hctx is marked inactive; callers must handle `BLK_MQ_NO_TAG` retries. Busy iterators rely on `tags->rqs[]` having been published after bit setting, so they explicitly tolerate `NULL`.
- Study notes: the main themes are fairness under shared tags, sleep/retry correctness when mappings change, and safe request iteration while completions race.
