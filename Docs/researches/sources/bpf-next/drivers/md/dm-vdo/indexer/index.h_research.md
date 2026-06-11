# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/index.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/index.h`
- Purpose: internal index object definition tying together layout, volume, volume index, zones, save state, chapter writer, callback, and per-zone queues.
- Important symbols: `struct index_zone`, `struct uds_index`, `index_callback_fn`, `enum request_stage`, and lifecycle helpers such as `uds_make_index()`, `uds_save_index()`, `uds_wait_for_idle_index()`.
- Integration/risk: this is the bridge between session-level API code and lower-level subsystems; flexible array `zone_queues[]` makes allocation sizing part of object correctness.
