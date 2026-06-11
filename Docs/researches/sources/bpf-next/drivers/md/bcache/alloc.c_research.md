# Research: sources/bpf-next/drivers/md/bcache/alloc.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/md/bcache/alloc.c`
- Bucket allocator and open-bucket data placement engine for bcache. It manages bucket generations/priorities, invalidation, freelists, allocator thread behavior, and per-write-stream sector allocation within open buckets.
- Key symbols: `bch_inc_gen()`, `bch_rescale_priorities()`, `bch_can_invalidate_bucket()`, `invalidate_buckets_{lru,fifo,random}()`, `bch_allocator_thread()`, `bch_bucket_alloc()`, `bch_bucket_alloc_set()`, and `bch_alloc_sectors()`. `pick_data_bucket()` tries to segregate flash-only vs cached-device traffic and preserve locality via `write_point`.
- Risks/study notes: correctness depends heavily on `bucket_lock`, pin counts, and ordering with `bch_prio_write()`; `invalidate_needs_gc` is a backpressure signal that can stall allocation until GC advances; the allocator thread intentionally keeps waiting after IO disable via `wait_for_kthread_stop()`, so shutdown sequencing matters.
