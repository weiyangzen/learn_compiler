# Research: sources/bpf-next/drivers/md/dm-rq.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-rq.c`
- Purpose: request-based device-mapper I/O path on top of `blk-mq`; owns request cloning, completion, requeue, stats accounting, and tag-set/queue setup.
- Important symbols: `struct dm_rq_target_io` is the per-request PDU carrying `md`, target pointer, original/clone requests, `map_info`, error state, completion byte count, and stats fields. `dm_mq_init_request_queue()` allocates/configures `blk_mq_tag_set`; `dm_mq_queue_rq()` is the main dispatch entry; `map_request()` drives target `clone_and_map_rq()` results.
- Completion flow: cloned bio partial completion uses `end_clone_bio()`, clone request completion uses `end_clone_request()`, and final policy is centralized in `dm_done()` with target `rq_end_io()` hooks and `DM_ENDIO_*` handling. Unmapped failures go through `dm_kill_unmapped_request()`.
- Configuration: module params `reserved_rq_based_ios`, `use_blk_mq` (compat-only), `dm_mq_nr_hw_queues`, `dm_mq_queue_depth`; helper getters clamp values via `__dm_get_module_param`.
- Dependencies/integration: depends on `dm-core.h`, `dm-rq.h`, blk-mq APIs, and target methods `clone_and_map_rq`, `release_clone_rq`, `rq_end_io`, `busy`. Uses `dm_stats_account_io()` on start/end and `dm_get`/`dm_put` to pin `mapped_device` across in-flight requests.
- Risks/study notes: ordering is subtle: original request completion must not race ahead of clone release; requeue paths must undo clone prep and stats/reference accounting correctly; `init_tio_pdu` changes `map_info` initialization semantics for immutable targets with per-I/O private data.
