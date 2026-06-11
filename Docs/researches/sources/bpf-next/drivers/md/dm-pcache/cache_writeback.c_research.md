# Research: sources/bpf-next/drivers/md/dm-pcache/cache_writeback.c

Source group: `group-002081-1d590928dffd`
Grouped report: `Docs/researches/groups/group-002081-1d590928dffd_research.md`

## `sources/bpf-next/drivers/md/dm-pcache/cache_writeback.c`
- Purpose: implements background writeback from persistent cache media to the backing device by scanning dirty ksets from `dirty_tail`, decoding keys, and issuing backing-device writes.
- Important symbols: `cache_writeback_fn()` is the delayed-work driver; `is_cache_clean()` validates on-media kset magic and CRC; `cache_kset_insert_tree()` decodes a kset into `writeback_key_tree`; `cache_wb_tree_writeback()` drains that tree and tracks completion through `writeback_ctx`; `writeback_ctx_end()` advances `dirty_tail` only after all writes succeed.
- Dependencies: uses backing-device request APIs (`backing_dev_req_create/submit/flush`), cache tree/key helpers, pmem reads via `copy_mc_to_kernel`, and workqueue/delayed-work infrastructure.
- Integration role: this is the writeback-mode durability pipeline for `dm-pcache`; it converts persisted cache index entries into real backing writes and advances the durable dirty-tail cursor.
- Risks: `is_cache_clean()` treats read/corruption failures as “clean” and simply delays retry, which avoids crashes but may stall progress. `cache_wb_tree_writeback()` deletes keys immediately after submission, so correctness relies on backing requests carrying complete write parameters. `last_kset_writeback()` trusts `next_cache_seg_id` from media without visible bounds checking here.
- Study notes: the design batches one kset at a time, builds an RB-tree of keys, then coalesces writes per key. `pending` starts at `1` in `cache_wb_tree_writeback()` so the completion path can unify “no writes submitted” and “all writes finished”.
