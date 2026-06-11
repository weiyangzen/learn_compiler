# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/frames.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/frames.py`
- Purpose: assigns stable DAP frame IDs per stop and memoizes frame iteration per thread.
- Important symbols/config: `_all_frames`, `_iter_map`, and `thread_ids` persist frame identity; `_frame_id_generator` walks `gdb.frames.frame_iterator`, preserving elided-frame metadata; `dap_frame_generator` filters/limits according to `includeAll`, `frame_low`, and `levels`.
- Dependencies/integration/risks: depends on `gdb.events.cont` to invalidate caches and on `.state.set_thread` when resolving a frame ID across threads; IDs are only stable within a stopped epoch, and memoization assumes linear consumption patterns.
