# Research: sources/babeltrace/include/babeltrace2-ctf-writer/clock.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/clock.h`
Purpose: legacy CTF writer API for concrete clock instances. Important symbols: `bt_ctf_clock_create()`, metadata accessors mirroring clock-class concepts, `bt_ctf_clock_set_time()`, and compatibility inline refcount wrappers `bt_ctf_clock_get/put()` delegating to `bt_ctf_object_*`. Dependencies: `object.h`, `types.h`, and an implicit relationship to `bt_ctf_stream_class_set_clock()`. Integration role: runtime clock objects are sampled when events are appended to streams, bridging trace metadata and emitted timestamps. Risks/study notes: comments describe reference-count ownership, but only inline compatibility helpers are visible here; there is potential naming confusion between old `get_offset`/`set_offset` and clock-class `*_offset_cycles`.
