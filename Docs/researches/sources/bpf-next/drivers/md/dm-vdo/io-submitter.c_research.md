# Research: sources/bpf-next/drivers/md/dm-vdo/io-submitter.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/io-submitter.c`
- Purpose: routes bio submission through dedicated work queues, tracks/stats bios, and opportunistically merges adjacent pending data bios before device submission.
- Important symbols/config:
  - `struct bio_queue_data`: per-submission-thread queue, plug, merge map, mutex.
  - `struct io_submitter`: flexible array of `bio_queue_data` plus rotation config.
  - Queue lifecycle hooks: `start_bio_queue`, `finish_bio_queue`, `bio_queue_type`.
  - Submission helpers: `count_all_bios`, `send_bio_to_device`, `vdo_submit_vio`, `submit_data_vio`.
  - Merge path: `get_mergeable_locked`, `map_merged_vio`, `merge_to_prev_tail`, `merge_to_next_head`, `try_bio_map_merge`.
  - Metadata path: `__submit_metadata_vio`, `vdo_submit_metadata_vio_wait`.
- Dependencies/integration:
  - Uses `int_map` as a sector-to-`vio` index keyed by first/last sectors of merged chains.
  - Tied to VDO threading/completion model (`vdo_make_thread`, `vdo_launch_completion_with_priority`, bio zones).
  - Stats update into `vdo->stats`.
- Risks:
  - Merge correctness relies on map updates for both head and tail sectors and on identical priority/direction.
  - `rotation_interval` is stored here but not used in this file; selection policy likely lives elsewhere.
  - Assertion treats `int_map_put` failure during merge bookkeeping as non-fatal; degraded merge behavior is possible under allocation failure.
- Study notes:
  - “Gap fill” and front merge are intentionally handled by `merge_to_next_head()` to preserve ordering compatible with funnel queues.
  - `submit_bio_noacct()` is used for async submission; blocking fallback exists only for early metadata I/O.
